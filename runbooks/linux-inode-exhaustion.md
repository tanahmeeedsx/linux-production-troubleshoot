# Linux Inode Exhaustion Runbook

## Symptoms
Writes fail with `No space left on device` even though `df -h` shows free capacity.

## Diagnose
```bash
df -i
find <mountpoint> -xdev -type f | wc -l
du -x --inodes -d 2 <mountpoint> 2>/dev/null | sort -n
```

Identify directories with unusually high file counts. Check application spool, cache, session, and log-retention behavior before deleting anything.

## Remediation
Apply the owning application's supported cleanup or retention policy. Archive required data first. Do not recursively delete unknown directories.

## Verify
Recheck inode utilization, confirm the affected service can create files, and add monitoring for inode percentage.