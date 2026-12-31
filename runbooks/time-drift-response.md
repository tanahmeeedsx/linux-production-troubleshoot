# Time Drift Response

## Trigger
Logs disagree across hosts, tokens fail validation or TLS reports certificate validity errors.

## Inspect

```bash
date -Is
timedatectl status
timedatectl timesync-status
systemctl --type=service --state=running | grep -Ei 'chrony|ntp|timesync'
```

If chrony is active, inspect `chronyc tracking` and `chronyc sources -v`.

## Diagnose
Identify the time daemon, configured source, synchronization state, offset and whether virtualization or cloud tooling owns clock discipline. Compare multiple hosts against an approved reference.

## Recovery
Restore connectivity to the approved time source or repair the active time client according to platform policy. Coordinate clock corrections because large time steps can affect databases, distributed systems and audit trails.

## Verify
Check synchronization state and offset over time. Confirm log ordering, authentication and TLS behavior have recovered.

## Safety
Do not run multiple time daemons or manually step a production clock without an approved plan.