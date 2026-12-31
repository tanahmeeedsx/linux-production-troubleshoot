# Cross-Service Log Correlation

## Objective
Build a reliable incident timeline from system and application logs.

## Collect a bounded time window

```bash
date -Is
timedatectl status
journalctl --since "30 minutes ago" --until "now" -o short-iso --no-pager
journalctl -u SERVICE --since "30 minutes ago" -o short-iso --no-pager
```

Replace `SERVICE` with the affected unit. For file-based logs, inspect only the relevant time range with `less`, `grep` or `awk`.

## Correlation method
1. Record the reported symptom and timezone.
2. Identify the first known-good and first known-bad timestamps.
3. Compare service logs, reverse-proxy logs, kernel messages and deployment events.
4. Normalize timestamps before comparing hosts.
5. Separate confirmed events from assumptions.

## Useful filters

```bash
journalctl -u SERVICE -p warning --since "2026-01-01 10:00:00"
journalctl -k --since "30 minutes ago"
```

Use actual incident dates; the example date is illustrative.

## Safety
Avoid dumping secrets or personal data into shared reports. Redact tokens, credentials, session IDs and customer information.

## Completion criteria
Produce a short timeline with timestamps, source, observation and confidence level.