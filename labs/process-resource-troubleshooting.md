# Process & Resource Troubleshooting

**Date:** 30 December 2026  
**Environment:** Ubuntu Linux workstation  
**Status:** Investigation completed; no active resource incident identified.

## Objective

Investigate process activity and system resource usage using standard Linux observability tools. The goal was to identify evidence of CPU, memory, swap, disk I/O, or service-related pressure without making unnecessary system changes.

## 1. Process identification

Commands used:

```bash
ps -eo pid,ppid,user,stat,%cpu,%mem,comm --sort=-%cpu | head -15
ps -fp 2236
pstree -aps 2236
```

The initial process snapshot showed desktop processes (GNOME Shell, Chrome, and Claude Desktop) and Jenkins' Java process. No obvious runaway CPU process was identified from the snapshot alone.

Jenkins was confirmed as a systemd-managed Java service:
- Unit: `jenkins.service`
- Main PID during investigation: `2236`
- User: `jenkins`
- State before stopping: active/running
- Main process command: Java running Jenkins
- Listener: TCP port `8080`

The Java thread entries shown by `pstree` (for example, `{java}`) were threads belonging to the Java process, not separate application processes.

## 2. Jenkins service and workload

Jenkins was serving the local web UI on port 8080. Its startup journal reported successful initialization and that Jenkins was fully up and running.

The configured job was `incident-management-pipeline`, connected to:

`https://github.com/tanahmeeedsx/incident-management-v2/`

The UI showed build #8 as the last successful build and build #6 as the last failed build. The displayed build activity was from 14 November 2026, so there was no evidence of a recent pipeline run during this investigation. An active Jenkins service does not imply that a pipeline is currently executing.

Jenkins was not needed for current work, so it was stopped and disabled from automatic startup:

```bash
sudo systemctl stop jenkins
systemctl is-active jenkins
sudo systemctl disable jenkins
```

Verification returned `inactive`. The systemd startup symlink was removed. Jenkins data, jobs, and configuration were not deleted. To start it again when needed:

```bash
sudo systemctl enable --now jenkins
```

## 3. CPU investigation

Commands used:

```bash
uptime
top
pidstat -u 1 5
mpstat -P ALL 1 3
```

Evidence collected:
- Load average at one observation: `0.12, 0.37, 0.35`.
- `top` showed approximately 98.7% CPU idle in its snapshot and no zombie processes.
- Five one-second `pidstat` samples showed low average CPU use for the observed processes: GNOME Shell about 4.78%, terminal about 2.19%, Jenkins Java about 0.40%.
- `mpstat` reported 96.55% average CPU idle across 16 logical CPUs during the three sampled intervals.

**Assessment:** No sustained CPU saturation was observed. These are short samples and do not rule out intermittent or historical spikes.

## 4. Memory and swap investigation

Commands used:

```bash
free -h
vmstat 1 5
ps -eo pid,ppid,user,%mem,rss,comm --sort=-rss | head -15
cat /proc/pressure/memory
cat /proc/meminfo | grep -E 'MemAvailable|SwapTotal|SwapFree|Dirty|Writeback|Slab|SReclaimable'
sudo journalctl -k -b --no-pager | grep -Ei 'out of memory|oom-kill|killed process|memory cgroup out of memory'
```

### Memory snapshot

At the final observation:

| Metric | Value |
|---|---:|
| Total RAM | 6.6 GiB |
| Used RAM | 4.1 GiB |
| Free RAM | 1.5 GiB |
| Buff/cache | 1.5 GiB |
| Available RAM | 2.5 GiB |
| Total swap | 4.0 GiB |
| Used swap | 1.2 GiB |
| Free swap | 2.8 GiB |

`/proc/meminfo` reported:
- `MemAvailable`: 2,678,928 kB (about 2.55 GiB)
- `SwapTotal`: 4,194,300 kB
- `SwapFree`: 2,947,500 kB
- `Dirty`: 3,472 kB
- `Writeback`: 0 kB
- `Slab`: 567,072 kB
- `SReclaimable`: 279,160 kB

Memory PSI showed `some` and `full` averages of 0.00% over the 10-, 60-, and 300-second windows at the time of observation. The cumulative `total` counters are historical stall time and should not be interpreted as current pressure.

The five `vmstat` samples showed minor swap-in/out activity in two samples and zero swap activity in the other three. There was no sustained swapping in this short sample.

The current-boot kernel journal grep returned no matching OOM-killer or out-of-memory messages. This only establishes that no matching event was found in the current boot's queried journal.

The largest RSS entries were Chrome processes (roughly 610 MiB, 551 MiB, and 378 MiB) and Claude Desktop processes (roughly 338 MiB and 258 MiB). RSS values across processes should not simply be summed as shared pages may be counted more than once.

**Assessment:** Available memory was about 2.5 GiB and memory PSI showed no current pressure. Swap was occupied, but the short `vmstat` sample did not show sustained swap activity. No OOM event was found in the current boot journal. No process needed to be killed based on this evidence.

## 5. Disk I/O investigation

Commands used:

```bash
iostat
cat /proc/pressure/io
```

The NVMe device `nvme0n1` showed low utilization in the observed samples (about 0.76% in the first sample and about 0.70% in a later sample), with low read/write wait times. CPU I/O wait remained near zero. I/O PSI averages were 0.00% for the 10- and 300-second windows, with a small 0.04% 60-second average in the captured output.

**Assessment:** No disk I/O saturation was observed during sampling.

## 6. Final diagnosis

No active CPU, memory, or disk I/O resource incident was identified during this investigation.

| Area | Evidence-based result |
|---|---|
| CPU | High idle time; no sustained saturation in sampled intervals |
| Memory | About 2.5 GiB available; memory PSI averages were zero |
| Swap | About 1.2 GiB occupied; no sustained swap activity in short sample |
| OOM | No matching OOM event found in current boot journal |
| Disk I/O | Low NVMe utilization and near-zero I/O wait |
| Jenkins | Stopped and disabled from automatic startup |

## 7. Actions and lessons

- Stopped Jenkins because its pipeline was not currently needed.
- Disabled Jenkins automatic startup while preserving its jobs and configuration.
- Did not kill Chrome, Claude Desktop, or other processes based only on a single RSS snapshot.
- Did not drop filesystem caches, disable swap, force memory reclamation, or change kernel settings.
- Used multiple signals (process snapshots, CPU sampling, PSI, `vmstat`, `iostat`, and kernel journal) rather than diagnosing from one command.

### Operational lessons

1. A high-looking swap-used value alone does not prove active memory pressure.
2. `MemAvailable` is more useful than `MemFree` alone when assessing whether memory can be allocated.
3. CPU and I/O snapshots are not proof of long-term health; sample over time and correlate metrics.
4. RSS is resident memory, but summing RSS across processes can double-count shared memory.
5. A running CI server does not mean a pipeline is actively executing.
6. Stop/disable services only when their operational role is understood; disabling affects startup behavior, not removal of service data.

**Limitations:** This was a point-in-time workstation investigation, not a long-duration production performance test. Historical peaks, other boots' OOM events, and intermittent incidents were outside the scope of the captured evidence.

## Troubleshooting takeaways

- A single CPU or memory snapshot is not enough to establish a sustained resource incident; compare trends and correlate with service activity.
- Distinguish a process from its systemd unit and inspect its parent/process tree before taking action.
- Check memory availability, swap activity, pressure-stall information, and OOM logs together rather than treating swap usage alone as proof of memory exhaustion.
- Identify the owner and purpose of a service before stopping or disabling it.
