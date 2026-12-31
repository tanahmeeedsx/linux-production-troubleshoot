# systemd Dependency Ordering

## Purpose
Diagnose services that start before required dependencies or fail because unit relationships are misunderstood.

## 1. Inspect the unit
```bash
systemctl cat example.service
systemctl show example.service -p Requires -p Wants -p After -p Before -p BindsTo
systemctl list-dependencies example.service
```
Distinguish requirement relationships (Requires/Wants) from ordering relationships (After/Before).

## 2. Inspect failure evidence
```bash
systemctl status example.service --no-pager
journalctl -u example.service -b --no-pager
systemd-analyze critical-chain example.service
```
Identify whether the dependency was absent, failed, or merely started later.

## 3. Review the intended dependency
Confirm whether the service needs a network-online target, mount, socket, database, or another unit. Avoid adding broad dependencies without understanding boot behavior.

## 4. Correct safely
Use a drop-in override under `/etc/systemd/system/example.service.d/` rather than editing vendor unit files. Run `systemd-analyze verify` on the relevant unit where supported, then reload systemd and schedule a controlled restart only if needed.

## 5. Verify
Check unit state, dependency ordering, boot critical chain, and application readiness.

**Safety:** Incorrect dependencies can delay or break boot. Keep a rollback copy and ensure console/recovery access before changing critical units.