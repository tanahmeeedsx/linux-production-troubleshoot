# Disk and Filesystem Recovery Checks

**Date:** 2026-12-30

## Objective
Check filesystem capacity, inode availability, block-device layout, and mounted filesystems before considering recovery actions.

## Findings
- Root filesystem: ext4 on `/dev/nvme0n1p2`, 299G total, 111G used, 173G available (40% used).
- Root inode usage: approximately 7%; inode exhaustion was not indicated.
- EFI partition: vfat, with very low usage.
- A second vfat partition was visible but not mounted.
- Snap loop devices were mounted read-only as expected.

## Outcome
No capacity or inode emergency was found. No filesystem repair was attempted. In particular, do not run a repair-mode `fsck` against a mounted root filesystem; recovery requires an appropriate offline procedure and verified backups.
