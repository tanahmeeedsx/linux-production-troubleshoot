# Process File Descriptor Leak Runbook

## Symptoms
A service reports `Too many open files`, or its descriptor count grows continuously.

## Diagnose
```bash
cat /proc/<pid>/limits
ls /proc/<pid>/fd | wc -l
lsof -p <pid>
```

Compare descriptor count over time and identify repeated sockets, deleted log files, pipes, or files that are not being closed. Check system-wide file table pressure separately.

## Remediation
Fix the resource lifecycle in the application and ensure sockets/files are closed on success and error paths. Raise limits only after confirming the workload's legitimate requirement and system capacity.

## Verify
Monitor descriptor count, error rate, and process stability after deployment.