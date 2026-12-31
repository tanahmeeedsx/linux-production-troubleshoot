# Linux Kernel Module Load Failure Runbook

## Symptoms
A required driver or kernel module is unavailable after boot or kernel update.

## Diagnose
```bash
uname -r
lsmod
modinfo <module>
sudo modprobe -v <module>
journalctl -k -b --no-pager | tail -n 120
```

Check module availability for the running kernel, dependency errors, signing/enforcement policy, and initramfs contents. Preserve the exact error output.

## Remediation
Install the matching supported package or rebuild the module using the vendor's documented process. For Secure Boot systems, follow approved module signing steps. Avoid disabling security enforcement as a shortcut.

## Verify
Confirm module load, device availability, and expected kernel logs after reboot if required.