# SSH Troubleshooting

**Date:** 2026-12-30

## Objective
Verify the SSH daemon, configuration syntax, startup logs, and exposure without changing access settings.

## Checks and findings
- `systemctl status ssh`: service was **active (running)** and enabled.
- `journalctl -u ssh -b -n 20`: showed daemon startup and listening messages; no startup failure was observed.
- Today's SSH journal filtered for accepted/failed/invalid-user events returned no matching entries. This only means no matching records were present in the queried journal.
- `sshd -t`: configuration syntax passed.
- `/etc/ssh/sshd_config` permissions were root-owned and readable, not writable, by ordinary users.
- Effective settings: root login disabled, password authentication disabled, public-key authentication enabled, and access restricted with `AllowUsers`.
- SSH was listening on port 2222 on IPv4 and IPv6 interfaces.

## Outcome
SSH service and configuration checks passed. Key-only authentication and user restriction were observed. No configuration changes or restart were needed.
