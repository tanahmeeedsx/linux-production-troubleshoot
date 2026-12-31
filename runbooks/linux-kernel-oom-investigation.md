# Linux Kernel OOM Investigation Runbook

## Symptoms
A process is terminated unexpectedly and kernel logs report an out-of-memory event.

## Diagnose
```bash
free -h
vmstat 1 5
journalctl -k -b --no-pager | grep -i -E 'oom|out of memory|killed process'
cat /proc/meminfo
```

Identify the affected process, memory pressure, cgroup/container limits, and whether the host or a cgroup triggered the event.

## Remediation
Reduce the workload's memory demand, correct an undersized limit using measured capacity, or add capacity through the approved change process. Do not disable OOM protection as a workaround.

## Verify
Monitor memory, OOM counters, restart behavior, and application health after the change.