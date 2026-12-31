# Mount Options Audit

## Objective
Inspect filesystem mount points and options before changing storage configuration.

## Read-only inventory

```bash
findmnt
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
lsblk -f
cat /etc/fstab
```

Use `findmnt --verify --verbose` to check fstab entries where supported.

## Review
For each relevant mount, record source, filesystem type, mount point and options. Understand options such as `ro`, `rw`, `noexec`, `nosuid`, `nodev`, `nofail` and systemd automount behavior.

## Troubleshooting
If a mount is missing, compare the configured UUID with `blkid` and `lsblk -f`. Inspect boot journal messages for mount failures.

## Safety
Do not run `mount -a`, remount a production filesystem, or edit fstab until every entry and recovery path has been reviewed. A malformed fstab can affect boot.

## Completion criteria
Produce a mount inventory and identify any mismatch without modifying mount state.