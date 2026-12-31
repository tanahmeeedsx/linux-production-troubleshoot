# systemd Timer Failure

## Trigger
A scheduled systemd task did not execute at the expected time.

## Inspect timer and service

```bash
systemctl list-timers --all
systemctl status TIMER.timer --no-pager
systemctl status TIMER.service --no-pager
systemctl cat TIMER.timer
systemctl cat TIMER.service
journalctl -u TIMER.timer -u TIMER.service --since "7 days ago" --no-pager
```

Replace TIMER with the unit stem.

## Diagnose
Review `OnCalendar=`, timezone, `Persistent=`, unit enablement, dependencies, service exit status and whether a previous run is still active. Use `systemd-analyze calendar 'SCHEDULE'` to inspect calendar expressions.

## Recovery
Correct only the confirmed unit issue using a reviewed drop-in or package-supported configuration. Validate unit syntax before reload.

## Verify
Check the next elapse time with `systemctl list-timers`, then verify one safe execution and its exit status.

## Safety
Do not manually start a task that may have irreversible side effects until its idempotency and current state are confirmed.