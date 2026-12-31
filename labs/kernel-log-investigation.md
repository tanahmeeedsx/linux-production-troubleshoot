# Kernel Log Investigation

## Objective
Inspect kernel messages for device, filesystem, driver, network and resource events.

## Read-only commands

```bash
sudo journalctl -k -b --no-pager
sudo journalctl -k -b -p warning --no-pager
dmesg --level=err,warn
```

Use elevated access only when required by the system's permissions.

## Narrow the time window
Use `journalctl --since` and `--until` around the reported incident. Preserve timestamps and timezone when correlating with application logs.

## Look for
- I/O errors and filesystem warnings.
- OOM-killer activity.
- Device resets or driver failures.
- Link state changes and network driver messages.
- Hardware error reports.

## Interpretation
A warning is not automatically an active fault. Correlate repeated messages, affected devices, workload timing and current device state.

## Safety
Do not unload drivers, run filesystem repair, or change kernel parameters based only on a log line.

## Completion criteria
Document relevant messages, time range, affected component and corroborating evidence.