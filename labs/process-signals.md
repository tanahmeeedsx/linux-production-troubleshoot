# Linux Process Signals

## Objective
Understand process signals and choose the least disruptive action when a process is unhealthy.

## Inspect a process

```bash
ps -o pid,ppid,stat,etime,cmd -p PID
cat /proc/PID/status
kill -l
```

Use a PID you own or are authorized to inspect.

## Signal behavior
- `SIGTERM` requests graceful termination and can be handled by the process.
- `SIGINT` requests interruption.
- `SIGHUP` commonly asks daemons to reload, but behavior is application-specific.
- `SIGKILL` cannot be caught and prevents cleanup; reserve it for a justified last resort.

## Safe experiment
Start a disposable process in your own shell, such as `sleep 300`, record its PID, send `SIGTERM`, then verify it exited with `ps`. Do not experiment on production workloads.

## Troubleshooting workflow
Identify the process owner, parent, unit, open resources and application health before signaling. Prefer the service manager's documented reload/stop action for managed services.

## Safety
Never use broad patterns such as `pkill -9` during diagnosis. Confirm the exact PID immediately before any signal.

## Completion criteria
Explain the difference between graceful termination and forced termination, with evidence from the disposable test.