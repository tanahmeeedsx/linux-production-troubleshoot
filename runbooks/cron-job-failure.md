# Cron Job Failure

## Trigger
A scheduled task did not run, ran late or produced an unexpected result.

## Identify schedule and owner

```bash
crontab -l
sudo ls -l /etc/cron.d /etc/cron.daily /etc/cron.hourly
systemctl list-timers --all
journalctl -u cron --since "24 hours ago" --no-pager
```

The service name may be `crond` on some distributions.

## Diagnose
Check the correct user crontab, executable permissions, absolute paths, minimal cron environment, timezone, shell, working directory, lock files and exit status. Inspect task-specific logs and output redirection.

## Reproduce safely
Run the exact command as the scheduled user in a controlled environment. Avoid rerunning tasks that send messages, charge accounts, delete data or otherwise have side effects.

## Remediation
Make the smallest schedule or environment correction. Preserve the previous crontab and document the owner and expected frequency.

## Verify
Confirm the next scheduled execution, exit status, output and absence of duplicate concurrent runs.