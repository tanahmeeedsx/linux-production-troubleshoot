# Linux Time Synchronization Drift Runbook

## Symptoms
Logs disagree across hosts, certificates appear not yet valid, or distributed systems reject timestamps.

## Diagnose
```bash
timedatectl status
chronyc tracking
chronyc sources -v
```

Check synchronization state, selected source, offset, reachability, and recent time-service logs. Determine whether the host uses chrony, systemd-timesyncd, or another approved service.

## Remediation
Restore connectivity to approved time sources and correct service configuration through change control. Avoid manually stepping system time on a running production host unless the operational procedure explicitly permits it.

## Verify
Confirm synchronization and monitor offset across the affected fleet.