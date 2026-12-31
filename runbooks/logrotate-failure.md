# Logrotate Failure

## Trigger
Logs grow unexpectedly, rotation stops or logrotate reports configuration errors.

## Inspect configuration and state

```bash
sudo logrotate -d /etc/logrotate.conf
sudo logrotate -v /etc/logrotate.conf
systemctl list-timers --all | grep -i logrotate
journalctl -u logrotate --since "7 days ago" --no-pager
```

The verbose command can perform rotation depending on invocation and state; use the debug mode first and follow local policy before running it.

## Diagnose
Check syntax, include paths, ownership, permissions, state-file timestamps, retention, disk space and whether the application reopens the rotated log. Review the relevant postrotate script.

## Recovery
Back up the affected configuration. Correct one rule and validate with debug mode. Coordinate application reopen/reload behavior before forcing rotation.

## Verify
Confirm new log creation, ownership, compression, retention and continued application logging.

## Safety
Do not delete active logs or remove the logrotate state file to force a run without understanding the consequences.