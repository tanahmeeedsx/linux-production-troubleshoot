# File Descriptor Diagnostics

## Objective
Investigate file descriptor exhaustion and distinguish process limits from system-wide limits.

## Inspect limits and usage

```bash
ulimit -n
cat /proc/sys/fs/file-nr
cat /proc/sys/fs/file-max
```

For an authorized process:

```bash
cat /proc/PROCESS_ID/limits
find /proc/PROCESS_ID/fd -maxdepth 1 -type l | wc -l
ls -l /proc/PROCESS_ID/fd
```

Replace `PROCESS_ID` with a verified PID. Access may require elevated privileges.

## Correlate
Check application logs for `Too many open files`, inspect connection pools and determine whether descriptors are sockets, regular files, pipes or deleted files.

## Common causes
- Unclosed files or sockets.
- Excessive concurrent connections.
- Incorrect worker or connection-pool sizing.
- A process-level soft limit lower than expected.

## Safety
Do not raise limits blindly or restart a service before collecting evidence. A restart may temporarily hide a leak.

## Completion criteria
Record process FD count, configured soft/hard limits, system file table state and supporting application evidence.