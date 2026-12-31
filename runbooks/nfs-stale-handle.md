# NFS Stale File Handle

## Trigger
An application receives a stale file handle while accessing an NFS-mounted path.

## Inspect

```bash
findmnt -t nfs,nfs4
nfsstat -m
mount | grep -E ' type nfs| type nfs4'
journalctl -k --since "1 hour ago" | grep -i nfs
```

Use the relevant mount point and check client/server health with the storage team.

## Diagnose
A stale handle can occur when the server-side object or export changes while a client retains an old file handle. Check server export changes, filesystem replacement, failover events and whether only one client is affected.

## Recovery
Coordinate with the NFS owner. Confirm application impact and open-file behavior before considering remounting. A remount can interrupt processes using the mount and should be scheduled through the approved procedure.

## Verify
Confirm mount health, expected files, read/write access where authorized, and application recovery.

## Safety
Do not force-unmount a busy production NFS mount or delete local mountpoint contents as a workaround.