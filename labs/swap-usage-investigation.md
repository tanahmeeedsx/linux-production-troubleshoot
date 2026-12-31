# Swap Usage Investigation

## Objective
Determine whether swap activity reflects memory pressure or merely pages that were moved out earlier.

## Inspect

```bash
free -h
swapon --show
vmstat 1 10
cat /proc/pressure/memory
grep -E '^(MemAvailable|SwapTotal|SwapFree|Dirty|Writeback):' /proc/meminfo
```

## Interpret
- Non-zero swap usage alone does not prove current memory pressure.
- In `vmstat`, sustained non-zero `si` and `so` indicate swap-in and swap-out activity during the sample.
- Low `MemAvailable`, memory PSI and OOM events add context.
- Correlate with workload latency and process resident memory.

## Find large consumers

```bash
ps -eo pid,comm,rss,%mem --sort=-rss | head -20
```

## Safety
Do not run `swapoff -a` or change swappiness as a first response. Disabling swap under pressure can worsen an outage.

## Completion criteria
State whether there is evidence of active pressure using multiple metrics, not swap occupancy alone.