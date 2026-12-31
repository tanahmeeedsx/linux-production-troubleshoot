# Inode Capacity Monitoring

## Objective
Distinguish exhausted inodes from exhausted filesystem blocks.

## Inspect mounted filesystems

```bash
df -hT
df -i
findmnt -T /
```

For a specific full filesystem, identify the mount point before searching. A large number of tiny files can exhaust inodes while byte usage remains moderate.

## Controlled directory count
On a chosen test directory only:

```bash
find /path/to/test-directory -xdev -type f | wc -l
find /path/to/test-directory -xdev -type d | wc -l
```

Avoid running broad recursive searches across the entire root filesystem during peak load.

## Diagnose
- High block usage: identify large files and growth sources.
- High inode usage: identify directories containing many small files.
- Sudden growth: correlate with application logs, caches, mail queues or temporary-file creation.

## Safety
Never delete files simply because they are numerous. Establish ownership, purpose, retention and service dependencies first.

## Completion criteria
Record block and inode utilization separately and identify a safe next diagnostic step.