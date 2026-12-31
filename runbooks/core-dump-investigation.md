# Core Dump Investigation

## Trigger
A process crashes repeatedly or generates a core dump.

## Inspect systemd-coredump state

```bash
coredumpctl list
coredumpctl info PID
journalctl -k --since "2 hours ago" | grep -Ei 'segfault|general protection'
```

Core dump support and storage location vary by distribution and configuration.

## Diagnose
Record executable, build/version, signal, timestamp, host, recent deployments and relevant application logs. Correlate crashes across replicas to distinguish a binary defect from host-specific behavior.

## Analysis
Use approved debugging tools and matching symbols in a controlled environment. Treat core files as sensitive: they may contain credentials, tokens, user data or application memory.

## Recovery
Use the application's rollback or failover procedure if impact requires it. Do not repeatedly restart a crash-looping process without understanding the trigger.

## Verify
Confirm crash frequency stops, health checks pass and the affected build/version is recorded.

## Safety
Restrict core dump access and retention; do not upload raw dumps to public issue trackers.