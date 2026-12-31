# GitHub Actions Runner Offline

## Purpose
Investigate self-hosted GitHub Actions jobs that remain queued because no eligible runner is available.

## 1. Confirm scheduling requirements
Check repository/org runner scope, labels, group access, workflow `runs-on` labels, concurrency limits, and whether the runner is disabled or busy.

## 2. Inspect the runner host
On the runner machine:
```bash
systemctl status actions.runner* --no-pager
journalctl -u 'actions.runner*' --since "30 minutes ago" --no-pager
df -h
free -h
uptime
```
Use the exact service unit name if the wildcard is not accepted by the local systemd version.

## 3. Check connectivity and registration
Verify outbound HTTPS/DNS connectivity to GitHub endpoints, system clock, proxy configuration, runner version, and registration status. Do not expose runner tokens or remove the runner registration as a first step.

## 4. Recover
Restore host/network health, then restart only the affected runner service if approved. Re-register only when evidence shows the registration is invalid and the replacement process is authorized.

## 5. Verify
Confirm the runner is online with the required labels and can execute a harmless validation job. Review runner isolation and cleanup before accepting untrusted pull requests.

**Safety:** Self-hosted runners execute repository code. Restrict access and do not run untrusted workflows on privileged infrastructure.