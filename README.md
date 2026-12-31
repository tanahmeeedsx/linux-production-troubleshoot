# Linux Production Troubleshooting

A hands-on lab journal for learning practical Linux operations and production-style troubleshooting.

The focus is on a safe workflow:

1. **Observe** the system before changing anything.
2. **Measure** resource usage and identify the largest consumers.
3. **Inspect** configuration and logs to understand what is happening.
4. **Change** only the specific thing that is understood and intended.
5. **Verify** the result with commands and evidence.

## Labs

| Lab | Topics | Status |
|---|---|---|
| [Disk usage investigation](labs/disk-usage-investigation.md) | `df`, `du`, filesystem usage, `/var` and `/var/lib` drill-down | Investigation documented; no cleanup performed |
| [Cron management](labs/cron-management.md) | Inspecting user crontab, identifying scheduled tasks, removing entries safely | Completed |
| [System journal inspection](labs/systemd-journal-inspection.md) | Journal files, disk usage inspection, reading system logs | Inspection documented; no journal vacuum performed |
| [System journal investigation](labs/system-journal-investigation.md) | Boot history, priority/time/PID filtering, Bluetooth and GNOME Keyring log correlation | Investigation documented; no speculative fixes applied |
| [Log management and logrotate](labs/log-management-logrotate.md) | logrotate configuration, dry-run, forced test rotation, compression and retention | Test completed |
| [Nginx service investigation](labs/nginx-service-investigation.md) | systemd status, journal logs, listening sockets, HTTP checks, configuration and access/error logs | Healthy service verified; no changes performed |
| [Nginx failure simulation and recovery](labs/nginx-failure-simulation-recovery.md) | Controlled invalid-port configuration, `nginx -t`, backup restoration and HTTP verification | Failure reproduced and recovered; no reload/restart or downtime |
| [Process and resource troubleshooting](labs/process-resource-troubleshooting.md) | Process trees, systemd services, CPU, RAM, swap, PSI, OOM journal checks and disk I/O | Investigation documented; no active resource incident found; Jenkins stopped and disabled |
| [Network troubleshooting](labs/network-troubleshooting.md) | Interfaces, routing, DNS, resolver cache, sockets, firewall, tracepath, MTR, HTTPS timing and SSH exposure | Investigation documented; no active connectivity failure found; no network or firewall changes |
| [SSH troubleshooting](labs/ssh-troubleshooting.md) | SSH service, journal, configuration syntax, authentication policy and listening sockets | Service and configuration checks passed; no changes |
| [Firewall troubleshooting](labs/firewall-troubleshooting.md) | UFW state, listening sockets, host INPUT policy and Docker packet-filter rules | Read-only inspection completed; UFW filtering inactive |
| [Disk and filesystem recovery](labs/disk-filesystem-recovery.md) | Filesystem capacity, inode usage, block devices and mount state | Capacity healthy; no repair required |
| [systemd failure recovery](labs/systemd-failure-recovery.md) | Failed units and overall system state | Zero failed units; system state running |
| [User and permission issues](labs/user-permission-issues.md) | User identity, group membership and account-file permissions | Permissions checked; no changes |
| [Package management](labs/package-management.md) | Pending updates, dpkg audit and APT dependency validation | Package database clean; dependencies valid; updates not installed |
| [Boot troubleshooting](labs/boot-troubleshooting.md) | Current-boot journal errors and boot-time measurement | Graphical target reached in 22.633 seconds; no boot changes |
| [Backup and recovery readiness](labs/backup-recovery.md) | Common backup paths and scheduled backup timers | Limited checks completed; no personal/system backup identified |
| [Production incident simulation](labs/production-incident-simulation.md) | Nginx service check and local HTTP response validation | Incident not reproduced; HTTP 200 verified |
| [Production readiness audit](labs/production-readiness-audit.md) | Uptime, load, memory, swap, root disk and failed units | Basic health audit completed; monitor memory/swap |

## Environment

- OS: Ubuntu Linux
- Workstation used for the labs: local development laptop
- Test-only logrotate files were created under `/tmp/logrotate-lab`.
- System configuration was inspected read-only unless a change is explicitly described in a lab.

## Safety principles

- Start with read-only commands such as `df`, `du`, `systemctl status`, `journalctl`, and `logrotate -d`.
- Do not delete files from `/var/lib`, Snap, containerd, or system log directories manually.
- Understand ownership, permissions, retention, and service reopen behavior before changing log handling.
- Use an isolated test directory before testing rotation behavior.
- Record what was actually changed separately from what was only inspected.

## Repository structure

```text
.
├── README.md
└── labs/
    ├── cron-management.md
    ├── disk-usage-investigation.md
    ├── log-management-logrotate.md
    ├── network-troubleshooting.md
    ├── ssh-troubleshooting.md
    ├── firewall-troubleshooting.md
    ├── disk-filesystem-recovery.md
    ├── systemd-failure-recovery.md
    ├── user-permission-issues.md
    ├── package-management.md
    ├── boot-troubleshooting.md
    ├── backup-recovery.md
    ├── production-incident-simulation.md
    ├── production-readiness-audit.md
    ├── nginx-failure-simulation-recovery.md
    ├── nginx-service-investigation.md
    ├── process-resource-troubleshooting.md
    ├── system-journal-investigation.md
    └── systemd-journal-inspection.md
```

This repository records practical observations and verified outcomes. Values are snapshots from the lab session, not universal recommendations.


## Additional diagnostic labs

The following focused exercises extend the original workstation investigations with repeatable checks and evidence collection:

- [DNS resolution diagnostics](labs/dns-resolution-diagnostics.md)
- [TCP port connectivity](labs/tcp-port-connectivity.md)
- [NTP time synchronization](labs/ntp-time-synchronization.md)
- [Permissions and umask](labs/permissions-umask.md)
- [ACL inspection](labs/acl-inspection.md)
- [Inode capacity monitoring](labs/inode-capacity-monitoring.md)
- [Open file descriptors](labs/open-file-descriptors.md)
- [Disk I/O latency](labs/disk-io-latency.md)
- [Kernel log investigation](labs/kernel-log-investigation.md)
- [Service dependency analysis](labs/service-dependency-analysis.md)
- [Log correlation](labs/log-correlation.md)
- [Process signals](labs/process-signals.md)
- [Zombie process investigation](labs/zombie-process-investigation.md)
- [Swap usage investigation](labs/swap-usage-investigation.md)
- [CPU run queue analysis](labs/cpu-run-queue-analysis.md)
- [Mount options audit](labs/mount-options-audit.md)
- [Package repository diagnostics](labs/package-repository-diagnostics.md)
- [Unattended upgrades audit](labs/unattended-upgrades-audit.md)
- [sudo privilege audit](labs/sudo-privilege-audit.md)
- [SSH host key verification](labs/ssh-host-key-verification.md)

## Production runbooks

See the [production runbook index](runbooks/README.md) for incident-oriented procedures covering service failures, networking, storage, TLS, kernel events, backups, and recovery.
