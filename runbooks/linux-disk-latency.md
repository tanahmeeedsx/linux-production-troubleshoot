# Linux Disk Latency Runbook

## Symptoms
Applications experience slow reads/writes while CPU utilization may remain low.

## Diagnose
```bash
iostat -xz 1 5
vmstat 1 5
pidstat -d 1 5
lsblk -o NAME,TYPE,SIZE,MOUNTPOINTS
```

Correlate device utilization, latency, queue depth, and per-process I/O. Check kernel logs for storage resets or errors. Do not treat one metric as proof of a failing disk.

## Remediation
Identify the workload or storage-layer bottleneck before changing scheduler, filesystem, or cloud volume settings. Follow the provider's supported volume modification process and retain a rollback plan.

## Verify
Compare latency and application SLOs before and after the change.