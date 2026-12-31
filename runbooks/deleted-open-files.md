# Deleted but Open Files

Deleting a pathname does not release disk blocks while a process still holds the file open. This can explain a mismatch between `du` and `df`.

## Observe
```bash
df -hT
sudo lsof +L1
```

Look for large deleted files and identify the owning PID, process, and mount. `lsof` may not be installed.

## Diagnose
- Confirm the file is on the filesystem reporting high usage.
- Identify whether the process can safely reopen or rotate its logs.
- Check the service's documented log-reopen mechanism.

## Remediate
Use the application's supported log reopen/reload operation where possible. Restart only if required and approved. Do not truncate arbitrary file descriptors through `/proc` without understanding the impact.

## Verify
Recheck `df -h` and `lsof +L1`; confirm application logging continues normally.
