# Kernel OOM Response

## Trigger
A process is killed or the host becomes unstable due to memory exhaustion.

## Confirm event

```bash
journalctl -k --since "2 hours ago" | grep -Ei 'oom|out of memory|killed process'
free -h
vmstat 1 5
cat /proc/pressure/memory
ps -eo pid,comm,rss,%mem --sort=-rss | head -20
```

## Diagnose
Record the victim process, cgroup/container boundary, memory limit, host available memory, swap activity and workload changes. The OOM victim is not necessarily the root cause.

## Stabilize
Follow the service's incident procedure. Reduce incoming load or scale capacity through approved controls. Avoid killing unrelated processes or disabling OOM protections.

## Verify
Confirm memory pressure falls, the service recovers, restart loops stop and the workload remains within its configured limits.

## Follow-up
Review memory leak evidence, request limits, concurrency, cache growth and capacity trends. Record the timeline and customer impact.