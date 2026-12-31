# CPU Saturation Investigation

## Symptoms
Sustained high CPU, slow requests, elevated run queue, or timeouts. A single high sample is not enough to diagnose an incident.

## Observe
```bash
uptime
top -b -n 1 | head -n 25
ps -eo pid,ppid,comm,%cpu,%mem,etime --sort=-%cpu | head -n 15
mpstat 1 5
vmstat 1 5
```
If `mpstat` is unavailable, use `top` and `vmstat`. Compare user, system, idle, and I/O-wait time across multiple samples.

## Diagnose
- Identify whether one process or many processes consume CPU.
- Map a PID to its unit/container and deployment history.
- Check thread-level hotspots with approved tooling.
- Correlate CPU with request volume, latency, scheduled jobs, and logs.
- Distinguish CPU saturation from I/O wait or steal time.

## Remediate safely
Prefer reducing incoming load, pausing a confirmed runaway job through its owner, or rolling back a known bad release. Do not kill processes solely because they appear at the top of `ps`.

## Verify
Repeat the same measurements and compare against the baseline. Confirm service latency and error rate improve; document the process, cause, and duration.
