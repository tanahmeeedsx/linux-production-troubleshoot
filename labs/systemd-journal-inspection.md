# Systemd Journal Inspection

**Session:** 27 December 2026  
**Goal:** Inspect persistent system journal storage and understand where journal disk usage comes from.

## Inspect journal files

```bash
sudo du -ah /var/log/journal | sort -h | tail -15
```

The output included individual journal files around 89M, including a user journal file under the machine-specific directory in `/var/log/journal`. This command identifies large paths; a large individual journal file is not, by itself, proof that the journal is unhealthy.

## Useful journalctl commands

```bash
# Recent system journal entries
sudo journalctl -n 50

# Entries from the current boot
sudo journalctl -b

# Errors and more severe messages from this boot
sudo journalctl -p err -b

# Journal disk usage summary
sudo journalctl --disk-usage

# Follow new journal messages
sudo journalctl -f
```

## Outcome and safety

- Persistent journal files were inspected by disk usage.
- Individual journal files around 89M were observed.
- No journal vacuum, deletion, or retention configuration change was performed in the recorded inspection.
- Use `journalctl --disk-usage` for journald's own accounting; `du` reports filesystem directory sizes.
- Before using `journalctl --vacuum-size`, `--vacuum-time`, or changing journald retention settings, inspect the current policy and decide how much history must be retained.

## Next investigation

Use `sudo journalctl -p err -b` to inspect current-boot errors, then correlate messages with the affected service and timestamps. Do not treat every warning or notice as an incident without context.

## Troubleshooting takeaways

- Use `journalctl --disk-usage` for the journal's aggregate footprint and `du` when individual files or directories need investigation.
- A large journal file is not automatically a fault; correlate size with retention policy and available filesystem space.
- Prefer inspecting retention settings and running a dry/controlled plan before any vacuum operation.
- This session was inspection-only, so no journal data was removed.
