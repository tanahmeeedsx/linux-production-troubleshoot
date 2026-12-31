# Linux Swap Thrashing

## Purpose
Determine whether heavy swap activity is causing latency and whether the root cause is memory pressure.

## 1. Measure current state
```bash
free -h
swapon --show
vmstat 1 10
cat /proc/pressure/memory
```
In `vmstat`, observe sustained si/so activity alongside run queue and I/O wait; nonzero swap allocation alone does not prove thrashing.

## 2. Find memory consumers
```bash
ps -eo pid,comm,rss,%mem --sort=-rss | head -20
systemd-cgtop
journalctl -k --since "1 hour ago" | grep -iE 'oom|memory'
```
Check container/cgroup limits and workload changes.

## 3. Diagnose
Correlate reclaim/swap activity with application latency, memory pressure stall information, OOM events, and storage latency. Identify whether memory is leaked, overcommitted, or legitimately needed.

## 4. Mitigate
Reduce or pause noncritical workload using approved controls, fix leaks, or scale capacity. Do not run `swapoff -a` during pressure; it can force pages back into RAM and worsen an incident.

## 5. Verify
Watch memory PSI, swap-in/out rates, OOM events, and application latency after remediation.

**Safety:** Preserve enough memory for the OS and critical services. Avoid killing processes based only on RSS rankings.