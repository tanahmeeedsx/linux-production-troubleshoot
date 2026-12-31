# Linux DNS Resolver Failure Runbook

## Symptoms
Hostnames fail to resolve while direct IP connectivity may still work.

## Diagnose
```bash
getent ahosts <hostname>
dig <hostname>
resolvectl status
journalctl -u systemd-resolved -b --no-pager
```

Check resolver addresses, search domains, link-specific settings, cache state, and upstream reachability. Compare system resolver behavior with direct DNS queries where policy permits.

## Remediation
Restore the approved resolver path or correct the specific configuration issue. Flush cache only when stale data is established; do not replace enterprise DNS settings with arbitrary public resolvers.

## Verify
Test internal and external names required by the host and confirm resolver logs are healthy.