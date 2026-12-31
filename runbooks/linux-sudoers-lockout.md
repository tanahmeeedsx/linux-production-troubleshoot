# Sudo Access Lockout Runbook

## Scope
Recover authorized administrative access without weakening privilege controls.

## Diagnose
```bash
id <user>
groups <user>
sudo -l -U <user>
visudo -c
```

Check group membership, included sudoers files, syntax errors, directory permissions, and recent access-management changes. Use an approved console or break-glass path if normal sudo access is unavailable.

## Remediation
Correct the specific syntax or group issue using a privileged, audited session. Always validate with `visudo` before applying changes. Do not grant unrestricted sudo as a temporary fix.

## Verify
Test the intended command as the target user and confirm the audit trail.