# Linux I/O Wait and Storage Latency

## Purpose
Investigate elevated I/O wait or slow application storage operations without assuming CPU is the bottleneck.

## 1. Capture a baseline
```bash
iostat -xz 1 5
vmstat 1 5
df -hT
df -ih
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
```
Install/use sysstat only through approved package management if `iostat` is unavailable.

## 2. Identify affected device and workload
Correlate device utilization, queue depth, await, throughput, and application latency. Use `iotop` or process-level metrics if available and authorized.

## 3. Check for common causes
Look for backup jobs, log bursts, database checkpoints, noisy neighbors, filesystem errors, saturated network storage, or a recent workload change. Inspect kernel logs for block-device resets and filesystem warnings.

## 4. Remediate
Throttle or reschedule noncritical I/O only with owner approval. For cloud volumes, compare provisioned performance and service metrics. Do not run filesystem repair against a mounted filesystem.

## 5. Verify
Repeat the same measurements and application transaction. Record device, time window, latency, throughput, and any workload changes.

**Safety:** High I/O wait is a clue, not a diagnosis. Avoid destructive disk tests on production volumes.