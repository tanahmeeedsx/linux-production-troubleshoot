# CPU Run Queue Analysis

## Objective
Distinguish CPU saturation from tasks waiting on I/O or other resources.

## Sample system metrics

```bash
uptime
nproc
vmstat 1 10
mpstat -P ALL 1 5
ps -eo pid,stat,psr,pcpu,comm --sort=-pcpu | head -20
```

`mpstat` is part of sysstat on many distributions; note if it is unavailable.

## Interpret
- Compare load average with the number of logical CPUs.
- In `vmstat`, the `r` column shows runnable tasks and `b` shows blocked tasks.
- Per-CPU utilization can reveal one saturated core hidden by aggregate CPU usage.
- High load with high I/O wait may not be a CPU compute bottleneck.

## Correlate
Compare the sample with application latency, deployment changes and scheduled jobs. Take multiple samples rather than relying on one snapshot.

## Safety
Do not kill high-CPU processes without identifying their service owner and impact.

## Completion criteria
Classify the observed condition as CPU contention, I/O wait, or inconclusive, and support it with sampled metrics.