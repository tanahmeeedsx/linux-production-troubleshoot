# DNS Resolution Diagnostics

## Objective
Separate name-resolution failures from routing, transport, and application failures.

## Baseline
Run without changing resolver configuration:

```bash
date -Is
cat /etc/resolv.conf
resolvectl status
getent ahosts example.com
resolvectl query example.com
```

If `dig` is installed, compare the system resolver with a direct query to the configured DNS server:

```bash
dig example.com
dig +time=2 +tries=1 example.com
```

Do not assume that a public DNS server is reachable or permitted on every network.

## Diagnostic branches
- `getent` fails and direct DNS times out: inspect link state, routes, VPN and firewall policy.
- Direct DNS succeeds but `getent` fails: inspect NSS order in `/etc/nsswitch.conf` and local resolver state.
- One hostname fails: check spelling, search domains, split DNS and authoritative records.
- IP connectivity works but names fail: focus on resolver path rather than restarting unrelated services.

## Evidence to record
Capture timestamp, interface, active DNS servers, query result, latency and whether the failure affects one or all names.

## Safety
Do not overwrite `/etc/resolv.conf` or flush caches as a first step. Identify whether NetworkManager, systemd-resolved, VPN software or DHCP owns resolver configuration.

## Completion criteria
Explain which layer failed and support the conclusion with at least two independent observations.