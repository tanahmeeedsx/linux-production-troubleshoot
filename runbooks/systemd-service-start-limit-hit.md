# systemd Start Limit Hit Runbook

## Symptoms
A service repeatedly exits and systemd reports `Start request repeated too quickly` or a start-limit condition.

## Diagnose
```bash
systemctl status <service> --no-pager
journalctl -u <service> -b --no-pager
systemctl show <service> -p Restart -p RestartUSec -p StartLimitBurst -p StartLimitIntervalUSec
```

Find the original process failure before changing restart settings. Check configuration, permissions, dependencies, and resource pressure.

## Remediation
Fix the underlying failure first. Adjust restart policy only when justified by the workload. After correcting the cause, use `systemctl reset-failed <service>` if required, then start and observe the service.

## Verify
Confirm stable uptime and absence of repeated failures in the journal.