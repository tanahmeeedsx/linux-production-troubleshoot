# Linux Log Rotation Failure Runbook

## Symptoms
Log files grow unexpectedly, disk usage rises, or applications continue writing to renamed files.

## Diagnose
```bash
systemctl status logrotate.timer --no-pager
journalctl -u logrotate.service -b --no-pager
sudo logrotate -d /etc/logrotate.conf
sudo lsof +L1
```

Review configuration syntax, state file, permissions, retention rules, and application reopen behavior. Debug mode should be used before forcing rotation.

## Remediation
Correct the specific rule or permission issue. Use the application's supported reopen signal or post-rotate hook. Do not truncate active logs blindly.

## Verify
Confirm rotation, compression, retention, and disk usage behave as intended.