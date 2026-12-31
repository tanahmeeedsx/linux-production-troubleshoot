# SSH Authentication Failure Runbook

## Scope
Diagnose authorized SSH access failures without weakening host security.

## Checks
```bash
systemctl status ssh --no-pager
journalctl -u ssh -b --no-pager -n 100
ss -lntp | grep ':22'
ssh -vvv <user>@<host>
```

Confirm username, host key, network path, authentication method, account status, file ownership, and effective sshd configuration (`sshd -T`). Review authentication logs for the exact rejection reason.

## Remediation
Correct the specific key, permission, account, or configuration issue. Validate config with `sshd -t` before reload. Keep an existing administrative session open while testing a new one; never disable password or key controls broadly as a shortcut.

## Verify
Open a fresh session and confirm logs show the expected authentication method.