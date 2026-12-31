# SSH Security Audit

## Observe effective configuration
```bash
sudo sshd -t
sudo sshd -T | grep -Ei 'port|permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers|allowgroups'
sudo ss -lntp | grep ssh
systemctl status ssh --no-pager
```
Some distributions name the unit `sshd` rather than `ssh`.

## Review
- Confirm the listening interface and port match the intended exposure.
- Prefer key-based authentication where operationally supported.
- Restrict privileged login and allowed accounts according to policy.
- Check included configuration files, not only the main file.
- Review authentication logs and authorized-key ownership.

## Change safety
Do not disable password authentication until key access is tested in a second session. Keep console or out-of-band access available. Validate with `sshd -t` before reload.

## Verify
Open a new SSH session before closing the existing one. Confirm expected users can connect and unauthorized paths remain blocked.
