# Linux Boot Failure Triage Runbook

## Scope
Triage a host that fails to reach its normal multi-user or graphical target.

## Diagnose
Use the provider console or approved recovery environment. Inspect boot messages, failed systemd units, filesystem mount errors, kernel/initramfs changes, and recent package updates.

Useful commands in a recovery shell:
```bash
journalctl -xb --no-pager
systemctl --failed
lsblk -f
findmnt
```

## Remediation
Preserve logs and data first. Revert only the identified faulty configuration or package using the distribution's supported recovery procedure. Avoid filesystem repair on a mounted volume.

## Verify
Complete a normal reboot, confirm critical units are active, and check application health.