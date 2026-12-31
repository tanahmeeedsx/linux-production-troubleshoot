# Kernel OOM Investigation

## Collect evidence
```bash
journalctl -k -b --no-pager | grep -iE 'out of memory|oom-kill|killed process'
dmesg -T | grep -iE 'out of memory|oom-kill|killed process'
free -h
```

Access to kernel logs may require elevated privileges. Record the timestamp, victim process, memory cgroup, and workload context.

## Diagnose
- Determine whether the kernel OOM killer or a container/cgroup limit caused termination.
- Inspect service restart counts and application logs around the event.
- Check memory limits, workload spikes, and recent releases.
- Identify whether the killed process was a symptom or the main consumer.

## Recovery
Restore service only after confirming dependencies and data safety. Increase limits or host capacity only after validating sizing and operational impact. Do not blindly disable the OOM killer.

## Verify
Check service health, memory trends, restart counts, and whether OOM events recur. Preserve logs for incident review.
