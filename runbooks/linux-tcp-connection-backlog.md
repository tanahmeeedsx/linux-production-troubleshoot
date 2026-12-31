# TCP Connection Backlog Runbook

## Symptoms
New connections fail or queue while the host remains reachable.

## Diagnose
```bash
ss -lnt
ss -s
nstat -az | grep -E 'ListenOverflows|ListenDrops'
sysctl net.core.somaxconn
```

Identify the affected listener and compare its receive queue, configured backlog, and application accept rate. Check CPU saturation and file descriptor limits.

## Remediation
Fix application accept-loop or worker saturation first. Tune backlog limits only after measuring traffic and confirming kernel/application settings. Do not apply global sysctl changes without change control.

## Verify
Monitor queue depth, dropped connections, latency, and application errors under representative load.