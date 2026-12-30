# Boot Troubleshooting

**Date:** 2026-12-30

## Objective
Review current-boot error-priority journal entries and measure boot duration without modifying boot configuration.

## Findings
- The queried error-priority journal showed GNOME Keyring/PAM and Bluetooth connection messages.
- These entries did not, by themselves, establish a boot failure. The Bluetooth messages appeared related to transient device/profile connection handling.
- `systemd-analyze time` reported total startup of **22.633 seconds**:
  - Firmware: 1.960s
  - Bootloader: 1.824s
  - Kernel: 0.790s
  - Initrd: 1.611s
  - Userspace: 16.445s

## Outcome
The graphical target was reached and no boot failure was demonstrated. No bootloader, kernel, or service configuration was changed.
