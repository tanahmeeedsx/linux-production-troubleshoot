# Read-Only Filesystem Runbook

## Symptoms
Writes fail with `Read-only file system`; a mount may have been remounted read-only after filesystem or storage errors.

## Diagnose
```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
journalctl -k -b --no-pager | tail -n 150
dmesg -T | tail -n 100
```

Identify the mount, filesystem type, device, and underlying I/O errors. Check storage health and recent kernel messages.

## Remediation
Protect data first. Do not force a remount read-write when filesystem corruption or device failure is suspected. Follow the filesystem-specific offline check/repair procedure during an approved maintenance window, with verified backups.

## Verify
Confirm filesystem health, mount options, application writes, and storage alerts after recovery.