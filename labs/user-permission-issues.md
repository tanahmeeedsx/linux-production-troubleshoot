# User and Permission Issues

**Date:** 2026-12-30

## Objective
Inspect the current user's identity, group memberships, and critical account-file permissions.

## Findings
- Current user had UID 1000 and membership in the expected desktop/administrative groups, including `sudo`, `docker`, and `lxd`.
- `/etc/passwd` and `/etc/group` were root-owned and mode 644.
- `/etc/shadow` was root-owned, group `shadow`, and mode 640.

## Security note
Membership in `docker` or `lxd` can provide root-equivalent control over the host. Such membership should be limited to trusted users.

## Outcome
Critical account-file permissions looked normal. No user or permission changes were made.
