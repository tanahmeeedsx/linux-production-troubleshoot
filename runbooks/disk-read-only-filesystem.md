# Filesystem Unexpectedly Read-Only

## Trigger
Applications fail writes and a mounted filesystem reports read-only.

## Inspect without writing

```bash
findmnt -T /affected/path
mount | grep ' /affected '
df -hT /affected/path
sudo journalctl -k --since "1 hour ago" | grep -Ei 'I/O error|read-only|EXT4-fs|XFS'
lsblk -f
```

## Diagnosis
Determine whether the filesystem was intentionally mounted read-only or remounted after filesystem/device errors. Check storage health and kernel messages. Distinguish a full filesystem from a read-only mount.

## Recovery decision
If storage errors are present, stop writes and follow the filesystem-specific recovery procedure with a verified backup and maintenance window. Filesystem repair tools generally require the filesystem to be unmounted; never run them against a mounted production filesystem unless the tool explicitly supports that operation.

## Verify
After approved recovery, confirm mount options, kernel logs, read/write behavior using an approved test path, and application health.

## Safety
Do not force a remount read-write to hide underlying I/O or filesystem corruption.