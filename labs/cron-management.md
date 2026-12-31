# Cron Management

**Session:** 27 December 2026  
**Goal:** Inspect the current user's scheduled tasks and remove the entries that were no longer wanted.

## Inspect the crontab

```bash
crontab -l
```

Two entries were present:

```cron
* * * * * /home/tanjim-ahmed-tomal/Workspace/crontab/error-check.sh
0 2 * * * cd /home/tanjim-ahmed-tomal/Workspace/expense-tracker && /usr/bin/flock -n /tmp/expense-tracker-backup.lock ./scripts/backup.sh >> /home/tanjim-ahmed-tomal/Workspace/expense-tracker-backup.log 2>&1
```

They were configured to run `error-check.sh` every minute and run the Expense Tracker backup daily at 02:00. The backup used `flock -n` to avoid overlapping runs and appended output to a log file.

## Remove and verify

The user chose to have no user-level cron jobs. Both active lines were removed using:

```bash
crontab -e
crontab -l
```

The final listing contained only the default explanatory comments; no active user cron entries remained.

## Outcome and operational impact

- The per-minute error-check script is no longer scheduled.
- The daily Expense Tracker backup is no longer scheduled.
- The backup script itself was not deleted; only its cron schedule was removed.
- A similarly named log file was discussed during troubleshooting, but its exact origin was not confirmed. Do not assume the cron backup was definitively responsible.

## Production notes

- Removing a cron entry stops future scheduled runs; it does not terminate a job already running.
- Check user and system schedules when investigating: `crontab -l`, `sudo crontab -l`, `/etc/crontab`, and `/etc/cron.d/`.
- If backups are required, restore them with an intentional schedule and verify their output and logs.

## Troubleshooting takeaways

- Always capture `crontab -l` before editing so the scheduled workload and exact commands are understood.
- Check the command path, working directory, output redirection, and locking behavior; a scheduled backup can silently fail if any of these assumptions change.
- Removing a cron entry stops future scheduling; it does not remove the script or undo previous runs.
- After editing, verify with `crontab -l` rather than assuming the editor saved the intended result.
