# Package Management

**Date:** 2026-12-30

## Objective
Check pending package updates and verify the local dpkg database and APT dependency state.

## Checks and findings
- `apt list --upgradable` showed multiple pending updates, including APT, Docker components, containerd, and Claude Desktop.
- `sudo dpkg --audit`: no output, indicating no incomplete package installations were reported.
- `sudo apt-get check`: completed successfully without dependency errors.

## Outcome
Package database and dependency checks passed. Updates were deliberately not installed during this lab; package upgrades can take time and may require service restarts or a reboot.
