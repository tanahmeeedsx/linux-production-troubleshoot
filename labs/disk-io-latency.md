# Disk I/O Latency Diagnostics

## Objective
Determine whether storage latency or saturation contributes to slow application behavior.

## Baseline

```bash
uptime
vmstat 1 5
iostat -xz 1 5
cat /proc/pressure/io
```

`iostat` is provided by the sysstat package on many distributions. If unavailable, record that limitation rather than installing software without approval.

## Interpret carefully
- High `await` can indicate elevated I/O latency.
- High utilization may indicate a busy device, but interpretation depends on device type and virtualization.
- `vmstat` block I/O and process wait indicators provide additional context.
- I/O pressure stall information helps show whether tasks are stalled on I/O.

## Correlate
Compare application latency, storage metrics, kernel messages and workload changes over the same time window.

## Safety
Do not run destructive benchmarks or write-heavy tests on production storage. Avoid assuming a single metric proves a disk failure.

## Completion criteria
Capture a short metric sample and state whether evidence supports storage contention, with caveats.