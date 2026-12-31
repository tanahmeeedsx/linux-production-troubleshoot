# Graceful Shutdown Stall

## Trigger
A service or host takes unusually long to stop or reboot.

## Inspect current state

```bash
systemctl list-jobs
systemctl status SERVICE --no-pager
journalctl -b -1 -e --no-pager
journalctl --since "30 minutes ago" | grep -Ei 'stop job|timed out|shutdown|deactivat'
ps -eo pid,ppid,stat,wchan:32,etime,cmd
```

Use the previous-boot journal only if persistent journal storage is available.

## Diagnose
Identify the exact unit waiting, its stop timeout, child processes, open mounts, network filesystems and dependencies. A process in uninterruptible I/O sleep may not respond to signals until the kernel operation completes.

## Recovery
Follow the service-specific shutdown procedure. If a timeout adjustment is justified, document the reason and validate the unit configuration. Avoid force-killing critical storage or database processes.

## Verify
Confirm the unit reaches inactive state, dependent units stop in the intended order, and the next startup is healthy.

## Safety
Do not use forced reboot or power-off as routine troubleshooting. Preserve logs and obtain console access before recovery actions.