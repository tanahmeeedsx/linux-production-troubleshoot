# Linux Zombie Process Runbook

## Symptoms
`ps` or `top` shows processes in state `Z`; process count may grow while the parent process remains alive.

## Diagnose
```bash
ps -eo pid,ppid,stat,comm | awk '$3 ~ /^Z/ {print}'
ps -o pid,ppid,stat,cmd -p <parent-pid>
```

A zombie has already exited; it cannot be killed again. Identify the parent and inspect its logs and child-reaping behavior.

## Remediation
If the parent is a managed application, use its documented graceful restart procedure after assessing impact. Fix signal handling and child reaping in the application. Do not kill arbitrary parent processes.

## Verify
Confirm zombie count returns to normal and monitor whether the condition recurs.