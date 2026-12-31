# Mount and Filesystem Troubleshooting

## Observe
```bash
findmnt
lsblk -f
df -hT
journalctl -k -b --no-pager | grep -iE 'mount|filesystem|I/O error'
```

## Diagnose
- Confirm the expected device, UUID, filesystem type, and mount options.
- Check whether the mount is absent, read-only, or mounted at an unexpected path.
- Inspect kernel logs for I/O errors and device resets.
- Review `/etc/fstab` carefully; a bad entry can affect boot.

## Safety
Do not run filesystem repair tools against a mounted filesystem. Do not format, repartition, or force-mount a device to make an alert disappear. Capture `lsblk`, `findmnt`, and logs before changes.

## Recovery
Use the approved maintenance procedure for unmounting and repair. Validate backups and device identity before any repair operation.

## Verify
Confirm expected UUID and mount point, read/write behavior, application access, and boot configuration.
