# Sudo Privilege Audit

## Objective
Review sudo access and policy safely without changing privileges.

## Inspect

```bash
sudo -l
getent group sudo
sudo visudo -c
sudo grep -R -n -E '^[[:space:]]*[^#].*' /etc/sudoers /etc/sudoers.d 2>/dev/null
```

The final command may reveal usernames and operational policy; do not publish raw output without review and redaction.

## Review principles
- Prefer named groups and least privilege.
- Avoid broad `NOPASSWD: ALL` grants.
- Check included files, ownership and restrictive permissions.
- Confirm that command arguments cannot be abused to obtain an unrestricted shell.
- Validate policy syntax with `visudo -c`.

## Safe change process
Use `visudo` for edits so syntax is checked. Keep an existing privileged session open and have console recovery available. Make one narrow change and test it with a separate account/session.

## Safety
This lab is read-only. Do not remove administrator access or alter sudoers during an audit.

## Completion criteria
Summarize who has administrative access, the policy source and any least-privilege concern without exposing sensitive configuration.