# Memory Pressure Investigation

## Observe
```bash
free -h
vmstat 1 5
cat /proc/meminfo
ps -eo pid,comm,rss,%mem --sort=-rss | head -n 15
```

Focus on `MemAvailable`, swap-in/swap-out activity, and trends. Low `free` memory alone is not proof of pressure because Linux uses memory for cache.

## Diagnose
- Identify the largest resident processes and their owning services.
- Check whether memory grows continuously or follows normal workload cycles.
- Inspect cgroup/container memory limits where applicable.
- Correlate with application latency, garbage collection, and kernel OOM records.
- Review recent deployments and traffic changes.

## Safe response
Do not drop caches or disable swap as a reflex. Do not terminate a process until its role and impact are understood. Reduce load or restart a confirmed leaking service only under an approved plan.

## Verify
Track `MemAvailable`, swap activity, process RSS, and application health over time. A single snapshot after remediation is insufficient.
