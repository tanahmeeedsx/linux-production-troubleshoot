# Load Average Interpretation

Load average represents the average number of tasks runnable or in uninterruptible sleep over 1, 5, and 15 minutes. It is not a direct CPU percentage.

## Collect
```bash
uptime
nproc
top
vmstat 1 5
ps -eo state,pid,comm,wchan:24 --sort=state | head -n 30
```

## Interpret
- Compare load with available logical CPUs, but do not use a rigid threshold.
- High load with busy CPUs may indicate CPU contention.
- High load with substantial I/O wait or many blocked tasks may indicate storage or network-filesystem delays.
- A falling 1-minute value with higher 15-minute value may indicate recovery from an earlier spike.

## Next steps
Inspect the processes and kernel wait channels, then correlate with disk latency, application queues, and traffic. Avoid restarting services until the source of the load is identified.
