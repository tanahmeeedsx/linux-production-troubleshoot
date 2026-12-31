# Safe sudoers Changes

Incorrect sudoers syntax can lock administrators out of privilege escalation. Keep an existing privileged session open while making approved changes.

## Inspect
```bash
sudo -l
sudo visudo -c
```

## Edit
Use `sudo visudo` or `sudo visudo -f /etc/sudoers.d/<name>`; do not edit sudoers with a plain text editor. Use a narrowly scoped rule and avoid granting unrestricted command execution unless explicitly required.

## Validate
```bash
sudo visudo -c
sudo -l -U username
```

Test the intended command with the target account. Confirm file ownership and permissions for drop-in files (commonly root-owned and mode 0440).

## Rollback
Keep the original session open until validation succeeds. If a change is wrong, restore the previous known-good file through the privileged session. Record approval and rationale.
