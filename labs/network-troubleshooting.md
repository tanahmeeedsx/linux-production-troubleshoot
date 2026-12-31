# Lab 09 — Network Troubleshooting

**Date:** 30 December 2026  
**Environment:** Ubuntu workstation, Wi-Fi interface `wlp1s0`

## Objective

Investigate local network configuration, routing, DNS resolution, connectivity, listening sockets, firewall policy, and SSH exposure using read-only diagnostic commands. Follow the workflow: observe, test, interpret, and document. No firewall or network configuration changes were made.

## 1. Interface and route inspection

Commands:

```bash
ip -br addr
ip route
ip neigh
```

Findings:

- Wi-Fi interface `wlp1s0` was UP with IPv4 address `192.168.0.112/24`.
- Default route used gateway `192.168.0.1` through `wlp1s0`.
- The gateway appeared in the neighbor table as REACHABLE.
- Docker bridge interfaces for `172.17.0.0/16`, `172.18.0.0/16`, and `172.19.0.0/16` were DOWN at inspection time. This was not evidence of a Wi-Fi fault.

## 2. ICMP versus application connectivity

Tests:

```bash
ping -c 4 192.168.0.1
ping -c 4 1.1.1.1
curl -kI --connect-timeout 5 https://1.1.1.1
```

Both ping tests received no echo replies (100% packet loss in four probes each). However, the HTTPS request to Cloudflare succeeded and returned HTTP 301.

**Interpretation:** Failed ping does not prove Internet connectivity is down. ICMP echo may be filtered or not answered while TCP/HTTPS works.

## 3. DNS configuration and resolver behavior

Commands:

```bash
getent hosts google.com
resolvectl status
cat /etc/resolv.conf
ls -l /etc/resolv.conf
systemctl status systemd-resolved --no-pager
resolvectl statistics
sudo journalctl -u systemd-resolved -b --no-pager -n 50
```

Findings:

- The active DNS server configured for `wlp1s0` was the local router, `192.168.0.1`.
- `/etc/resolv.conf` was a symlink to systemd-resolved's stub configuration.
- The local stub address `127.0.0.53` forwarded DNS requests through systemd-resolved; it was not the external DNS server.
- systemd-resolved was active.
- The displayed resolver statistics included 205 cumulative timeouts, but the latest inspected service journal entries did not show a corresponding current-boot DNS failure. The cumulative counter alone was not treated as proof of a current incident.
- Direct `nslookup` queries to public resolvers 8.8.8.8, 1.1.1.1, and 1.0.0.1 resolved public domains successfully.

### DNS cache test

Repeated `resolvectl query google.com` requests returned a network lookup around 48.6 ms on the first query and cache responses around 1.2–1.4 ms on subsequent queries.

After:

```bash
sudo resolvectl flush-caches
resolvectl query google.com
```

the next lookup was reported as acquired via network in approximately 48.9 ms. This verified that the cache flush was followed by a fresh lookup. Returned Google IP addresses differed between queries, which can occur with DNS load balancing and response variation.

## 4. Listening sockets and process identification

Commands:

```bash
sudo ss -tulpn
ps -ww -fp 23563,23558
```

Notable observations:

- Nginx listened on TCP port 80 on all IPv4 and IPv6 interfaces.
- SSH listened on TCP port 2222 on all IPv4 and IPv6 interfaces.
- PostgreSQL listened on `127.0.0.1:5432`, not all interfaces.
- systemd-resolved exposed local DNS stub listeners.
- A Python process owned UDP sockets on port 3702, including WS-Discovery multicast addresses.
- Process inspection identified it as `python3 /usr/bin/wsdd --no-host --discovery --listen /run/user/1000/gvfsd/wsdd`, spawned by `/usr/libexec/gvfsd-wsdd`. This is associated with desktop network discovery; it was not killed.

## 5. Firewall inspection

Commands:

```bash
sudo ufw status verbose
sudo nft list ruleset
sudo iptables -S INPUT
sudo ip6tables -S INPUT
```

Findings:

- UFW status was inactive.
- The visible nftables rules were Docker-managed NAT and forwarding chains.
- Docker's IPv4 and IPv6 FORWARD chains had a DROP policy with Docker-specific forwarding rules.
- IPv4 and IPv6 host INPUT policies both reported `ACCEPT`.
- Therefore, the inspected host INPUT policies did not show a default inbound drop. This does not establish reachability from the public Internet; router filtering, upstream controls, and other network boundaries were not tested.
- No firewall rules were changed. The nftables output included a warning about an IPv6 MASQUERADE target; no repair was attempted because no related failure was established.

## 6. Network path and MTU

Commands:

```bash
tracepath -n 1.1.1.1
mtr --tcp --port 443 --report --report-cycles 10 1.1.1.1
```

Findings:

- tracepath discovered a path MTU of 1480 bytes (initial local PMTU was 1500).
- tracepath received responses from the local gateway and several upstream hops, then subsequent hops did not reply.
- TCP MTR to port 443 reached `one.one.one.one` with 0% reported loss across 10 probes.
- One intermediate hop reported 50% response loss and unusually high response-time variation, while later hops and the destination reported 0% loss.

**Interpretation:** An intermediate router may rate-limit or deprioritize diagnostic responses. Loss at an intermediate hop that does not continue to later hops is not, by itself, proof of forwarded traffic loss. The 10-probe report is a short sample, not a long-duration performance test.

## 7. HTTPS timing verification

Command:

```bash
curl -sS -o /dev/null -w 'HTTP: %{http_code}\nDNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nTotal: %{time_total}s\n' --connect-timeout 10 https://google.com
```

Observed:

| Metric | Result |
|---|---:|
| HTTP status | 301 |
| DNS lookup | 0.032056 s |
| TCP connect | 0.097070 s |
| TLS handshake complete | 0.176205 s |
| Total request | 0.459180 s |

HTTP 301 is a redirect response, not a connection failure. DNS, TCP, TLS, and HTTPS request completion all succeeded in this test.

## 8. SSH exposure and effective configuration

Commands:

```bash
sudo ss -lntp 'sport = :2222'
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers|listenaddress)'
```

Findings:

- `sshd` listened on `0.0.0.0:2222` and `[::]:2222`.
- Effective SSH configuration reported:
  - `port 2222`
  - `permitrootlogin no`
  - `passwordauthentication no`
  - `pubkeyauthentication yes`
  - `allowusers bgdsvc_tanjim26`
- Root login and password authentication were disabled, public-key authentication was enabled, and login was restricted to the listed account.
- Listening on all interfaces means the daemon can accept connections arriving through those interfaces, subject to network controls. Public Internet reachability was not verified.
- No SSH settings were changed.

## Final diagnosis

No active Internet connectivity failure was identified during this investigation:

- The Wi-Fi interface had an IPv4 address and a default route.
- DNS resolution and systemd-resolved cache behavior worked.
- HTTPS to Cloudflare and Google succeeded.
- TCP MTR reached the destination with 0% reported loss in the 10-probe sample.
- Ping and later tracepath probes did not receive replies, but those results are consistent with ICMP or diagnostic-response filtering and do not override successful application connectivity tests.

The host's inspected INPUT policies were ACCEPT and UFW was inactive. Docker maintained its own forwarding/NAT rules. SSH was exposed on all local interfaces but configured for key-only authentication, no root login, and an allowed-user restriction. Router-level and public Internet exposure were not tested.

## Changes made

None. All investigation commands were read-only. No process was killed, no firewall rule was added or removed, and no network, DNS, or SSH configuration was modified.

## Lessons learned

- A failed ping does not necessarily mean the Internet is unavailable.
- DNS resolver and queried domain are separate concepts.
- systemd-resolved's `127.0.0.53` is a local stub, not the upstream DNS server.
- DNS cache hits can substantially reduce repeated lookup latency.
- Intermediate-hop MTR loss must be interpreted alongside later hops and destination results.
- Docker's FORWARD policy is distinct from the host INPUT policy.
- Listening on all interfaces is not the same as proving public Internet reachability.
- Verify effective SSH authentication settings rather than assuming them from a config file.

## Troubleshooting takeaways

- Separate link/address/route checks from DNS and application-layer tests; success at one layer does not guarantee success at another.
- ICMP echo may be filtered or rate-limited. Confirm reachability with the actual protocol and port the application needs.
- A traceroute hop that does not reply is not necessarily a broken path if later hops and the destination respond.
- Review listening addresses and firewall policy together: loopback-only services have a different exposure profile from services bound to all interfaces.
- Keep firewall changes out of an investigation until the required traffic and current policy are understood.
