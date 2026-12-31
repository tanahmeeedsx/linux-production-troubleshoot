# Inode Exhaustion

A filesystem can reject new files even when byte capacity remains available if its inode pool is exhausted.

## Observe
```bash
df -hT
df -ih
findmnt
```

Identify the affected mount. Search likely application, cache, spool, or temporary directories rather than scanning the entire filesystem indiscriminately.

## Locate file-heavy directories
```bash
sudo find /var -xdev -type f -printf '%h\n' 2>/dev/null | sort | uniq -c | sort -nr | head -n 20
```
This can be expensive on large filesystems; run with care and narrow the starting path.

## Remediate
Identify ownership and retention policy before removing anything. Prefer application-supported cleanup and approved retention controls. Never delete arbitrary files under package databases or active application data.

## Verify
Recheck `df -i`, confirm the affected application can create files, and monitor inode consumption.
