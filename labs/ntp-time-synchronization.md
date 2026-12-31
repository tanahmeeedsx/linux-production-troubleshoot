# Time Synchronization Diagnostics

## Objective
Check whether system clock drift or time synchronization affects logs, TLS, authentication or distributed services.

## Inspect current state

```bash
date -Is
timedatectl status
timedatectl timesync-status
systemctl status systemd-timesyncd --no-pager
```

The active time service may instead be chrony or another managed client:

```bash
systemctl --type=service --state=running | grep -Ei 'chrony|ntp|timesync'
```

If chrony is installed:

```bash
chronyc tracking
chronyc sources -v
```

## Diagnose
Compare reported synchronization state, offset, source reachability and event timestamps. Check whether a VM host or cloud platform manages time synchronization.

## Common impact
- TLS certificates may appear not-yet-valid or expired.
- Kerberos and signed tokens can fail due to clock skew.
- Logs from different hosts may appear out of order.

## Safety
Do not manually step the production clock or enable a second time daemon. Confirm the approved time source and change procedure first.

## Completion criteria
Document the active time client, synchronization status, measured offset (if available), and next safe action.