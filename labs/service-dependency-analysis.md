# systemd Service Dependency Analysis

## Objective
Understand why a service starts, stops or waits by inspecting systemd unit dependencies.

## Select a non-critical unit
Use a service whose behavior you are authorized to inspect. Do not stop or restart it for this lab.

## Inspect

```bash
systemctl status SERVICE --no-pager
systemctl cat SERVICE
systemctl show SERVICE -p Wants -p Requires -p After -p Before -p PartOf
systemctl list-dependencies SERVICE
systemctl list-dependencies --reverse SERVICE
```

Replace `SERVICE` with a valid unit name.

## Understand the properties
- `Wants=` expresses a weaker dependency.
- `Requires=` expresses a stronger requirement.
- `After=` and `Before=` define ordering, not necessarily requirement.
- Reverse dependencies reveal units that may be affected by a change.

## Troubleshooting
Check the dependent unit's journal and dependency state before editing overrides. A service can be active while a dependency is degraded.

## Safety
Do not edit vendor unit files or run `daemon-reload` as part of read-only inspection. Use a reviewed drop-in and rollback plan for approved changes.

## Completion criteria
Draw a small dependency chain and explain the difference between requirement and ordering.