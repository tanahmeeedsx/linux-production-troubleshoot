# Linux File Descriptor Exhaustion

## Purpose
Investigate `Too many open files` errors and descriptor exhaustion at process or system level.

## 1. Identify scope
Capture affected process, service, timestamp, and error. Determine whether the limit is per-process, system-wide, or imposed by a container/runtime.

## 2. Inspect limits and usage
```bash
ulimit -n
cat /proc/sys/fs/file-nr
cat /proc/PID/limits
find /proc/PID/fd -maxdepth 1 -type l | wc -l
ls -l /proc/PID/fd | head
```
Run with appropriate permissions and replace PID. Avoid dumping sensitive file paths into public logs.

## 3. Identify descriptor types
Group open descriptors by socket, pipe, regular file, and deleted file. Use `lsof -p PID` if installed and authorized. Look for unclosed connections, excessive concurrency, or leaked file handles.

## 4. Remediate
Fix application lifecycle/connection pooling first. Adjust service limits only after capacity and memory implications are reviewed. Do not raise global limits as a substitute for identifying a leak.

## 5. Verify
Monitor descriptor count, service errors, and memory after the change. Confirm the count stabilizes under representative load.

**Safety:** Do not close arbitrary descriptors through /proc or kill a process without service-owner approval.