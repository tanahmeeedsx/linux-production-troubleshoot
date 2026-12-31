# Package Manager Lock Contention

## Trigger
APT or dpkg reports that another process holds a package database lock.

## Inspect the owner

```bash
ps -ef | grep -E '[a]pt|[d]pkg|unattended'
sudo fuser -v /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock /var/lib/apt/lists/lock /var/cache/apt/archives/lock
systemctl list-timers --all | grep -i apt
```

## Diagnose
Determine whether an update, unattended upgrade or package transaction is actively running. Review its logs and wait for normal completion when appropriate.

## Recovery
If a package process is genuinely stuck, follow the distribution's package recovery procedure and obtain approval before terminating it. After an interrupted transaction, inspect dpkg status and use the documented repair sequence.

## Verify
Confirm no package manager is still active, package database audit is clean, and dependency checks pass.

## Safety
Never delete lock files as a first response. A lock file's existence alone does not prove a stale lock; deleting it while a package process runs can corrupt package state.