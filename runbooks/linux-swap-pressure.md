# Linux Swap Pressure Runbook

## Symptoms
Latency rises during memory pressure and swap-in/swap-out activity increases.

## Diagnose
```bash
free -h
vmstat 1 10
sar -W 1 5
cat /proc/pressure/memory
```

Distinguish allocated swap from active swapping. Correlate swap activity with memory pressure, reclaim, OOM events, and application latency.

## Remediation
Identify memory growth or workload sizing issues. Reduce memory demand or add capacity through an approved change. Do not blindly disable swap or change swappiness without workload-specific testing.

## Verify
Monitor memory pressure, swap I/O, OOM events, and service latency.