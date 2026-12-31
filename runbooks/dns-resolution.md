# DNS Resolution Troubleshooting

## Separate name resolution from network reachability
```bash
getent ahosts example.com
resolvectl status
cat /etc/resolv.conf
ip route
```
Use a real affected hostname in place of the example.

## Diagnose
- Compare resolver configuration with the expected network/VPN environment.
- Query the configured resolver and, if approved, a known alternate resolver.
- Check search domains, split DNS, DNSSEC behavior, and stale caches.
- Test both A and AAAA records where IPv6 is relevant.
- Distinguish DNS failure from a successful lookup followed by routing or TLS failure.

## Remediate
Correct the source of resolver configuration (NetworkManager, systemd-resolved, DHCP, VPN, or managed config). Avoid overwriting `/etc/resolv.conf` blindly; it may be generated or symlinked.

## Verify
Repeat `getent` and the affected application request. Record resolver, hostname, returned addresses, and timestamp.
