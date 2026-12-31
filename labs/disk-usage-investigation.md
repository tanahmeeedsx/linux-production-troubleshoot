# Disk Usage Investigation

**Session:** 27 December 2026  
**Goal:** Find where disk space is being used without deleting data.

## Filesystem capacity

```bash
df -h /
```

Observed root filesystem: `/dev/nvme0n1p2`, 299G total, 111G used, 173G available, 40% used. It was not close to full at the time of inspection.

## Top-level directory usage

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

| Directory | Approximate size |
|---|---:|
| `/home` | 74G |
| `/var` | 23G |
| `/usr` | 9.2G |
| `/opt` | 1.2G |

## /var breakdown

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

| Directory | Approximate size |
|---|---:|
| `/var/lib` | 18G |
| `/var/log` | 4.0G |
| `/var/cache` | 850M |
| `/var/crash` | 52M |
| `/var/snap` | 17M |
| `/var/backups` | 6M |

## /var/lib breakdown

```bash
sudo du -xhd1 /var/lib 2>/dev/null | sort -h
```

| Directory | Approximate size |
|---|---:|
| `/var/lib/snapd` | 12G |
| `/var/lib/containerd` | 6.1G |
| `/var/lib/docker` | 212M |
| `/var/lib/jenkins` | 209M |
| `/var/lib/apt` | 187M |
| `/var/lib/dpkg` | 98M |
| `/var/lib/postgresql` | 64M |

## Snap storage inspection

```bash
sudo du -xhd1 /var/lib/snapd 2>/dev/null | sort -h
snap list --all
```

Observed: `snaps` 8.7G, `cache` 1.3G, `seed` 1.1G. The Snap listing included disabled older revisions for applications including VS Code, Chromium, Brave, Discord, and Firefox.

## Outcome and safety

- Disk usage was investigated from the filesystem down to large subdirectories.
- No files were deleted and no cleanup operation was performed.
- Snap revisions and containerd data were treated as items to investigate, not as files to manually remove.
- Never manually delete data inside `/var/lib/snapd` or `/var/lib/containerd`; use supported package/runtime management commands only after verifying what is safe.

## Command notes

- `df -h /`: filesystem capacity and free space.
- `du -xhd1 PATH`: one-level directory usage, staying on the same filesystem.
- `sort -h`: sort human-readable sizes.
- `2>/dev/null`: suppress permission/noise messages during inspection.

## Troubleshooting takeaways

- Compare filesystem-level usage (`df`) with directory-level usage (`du`); they answer different questions and can differ when files are deleted but still held open.
- Use `du -x` to stay on the same filesystem and avoid counting mounted volumes as part of the root filesystem.
- Drill down one directory at a time. Large Snap and containerd directories should be investigated with their own retention and cleanup tools, not by manually deleting files under `/var/lib`.
- The observed 40% root usage did not justify emergency cleanup.
