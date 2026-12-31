# systemd Mount Unit Failure Runbook

## Symptoms
A filesystem mount is missing and dependent services fail to start.

## Diagnose
```bash
systemctl status <mount-unit> --no-pager
systemctl cat <mount-unit>
journalctl -b -u <mount-unit> --no-pager
findmnt --verify
lsblk -f
```

Check unit naming, `/etc/fstab`, UUID/device identity, mount options, network dependencies, and filesystem errors.

## Remediation
Correct the verified source or unit configuration. Validate fstab syntax and dependencies before restarting affected services. Do not run filesystem repair on a mounted filesystem.

## Verify
Mount the intended device, confirm expected options and ownership, and check dependent services.