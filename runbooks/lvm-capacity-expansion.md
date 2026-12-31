# LVM Capacity Expansion Planning

## Trigger
A logical volume or filesystem needs additional capacity.

## Inventory first

```bash
lsblk -f
pvs
vgs
lvs -a -o +devices
df -hT
findmnt
```

Confirm the correct volume group, logical volume, filesystem type, underlying device and available free extents.

## Plan
1. Confirm storage expansion is approved and a backup/recovery path exists.
2. Verify the block device has actually been expanded by the hypervisor or cloud provider.
3. Identify whether a partition rescan/resize is required for the specific layout.
4. Choose filesystem-specific growth steps from the distribution and filesystem documentation.
5. Record before-state sizes and rollback limitations.

## Execution guardrails
Do not copy/paste generic `pvresize`, `lvextend` or filesystem-grow commands without matching them to the verified topology. Some growth operations are difficult or impossible to reverse.

## Verify
Compare `pvs`, `vgs`, `lvs`, `lsblk` and `df -hT`; confirm the application sees the new capacity.

## Safety
This runbook is a planning checklist, not authorization to resize storage.