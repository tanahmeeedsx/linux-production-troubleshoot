# Linux NTP Offset Alert Runbook

## Symptoms
Monitoring reports excessive clock offset or loss of synchronization.

## Diagnose
```bash
timedatectl show -p NTPSynchronized -p TimeUSec
chronyc tracking
chronyc sources -v
```

Check source reachability, offset, stratum, selected source, and time-service logs. Compare multiple hosts to distinguish a local issue from an upstream time source problem.

## Remediation
Restore access to approved time sources or correct the time service configuration. Coordinate large time corrections with application owners where timestamp ordering matters.

## Verify
Confirm offset returns within the service's tolerance and the alert clears.