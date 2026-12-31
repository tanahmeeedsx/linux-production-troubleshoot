# Production Runbooks

Practical, safety-first procedures that extend the hands-on labs. These are reference procedures, not evidence that every scenario has been executed on a production system.

## Runbooks

### Service and application
1. [Service restart and validation](service-restart.md)
2. [HTTP health-check failure](http-health-check-failure.md)
3. [HTTP 502 and 504 errors](http-502-504.md)
4. [Graceful shutdown stall](graceful-shutdown-stall.md)
5. [Cron job failure](cron-job-failure.md)
6. [systemd timer failure](systemd-timer-failure.md)

### CPU, memory, and kernel
7. [CPU saturation](cpu-saturation.md)
8. [Memory pressure](memory-pressure.md)
9. [Load average investigation](load-average.md)
10. [OOM investigation](oom-investigation.md)
11. [Kernel OOM response](kernel-oom-response.md)
12. [Core dump investigation](core-dump-investigation.md)

### Network and connectivity
13. [DNS resolution failures](dns-resolution.md)
14. [Network interface down](network-interface-down.md)
15. [Routing unreachable](routing-unreachable.md)
16. [Packet loss investigation](packet-loss-investigation.md)
17. [MTU path discovery](mtu-path-discovery.md)
18. [Conntrack table pressure](conntrack-table-pressure.md)
19. [Ephemeral port exhaustion](ephemeral-port-exhaustion.md)

### Storage and filesystems
20. [Inode exhaustion](inode-exhaustion.md)
21. [Deleted but open files](deleted-open-files.md)
22. [Mount and filesystem checks](mount-filesystem.md)
23. [Disk read-only filesystem](disk-read-only-filesystem.md)
24. [LVM capacity expansion](lvm-capacity-expansion.md)
25. [NFS stale handle](nfs-stale-handle.md)

### TLS, security, and package management
26. [TLS certificate expiry](tls-certificate-expiry.md)
27. [TLS handshake failure](tls-handshake-failure.md)
28. [ACL and permission diagnosis](acl-permissions.md)
29. [sudoers safe changes](sudoers-safe-changes.md)
30. [SSH security audit](ssh-security-audit.md)
31. [Firewall change planning](firewall-change-plan.md)
32. [Package manager lock](package-manager-lock.md)
33. [Logrotate failure](logrotate-failure.md)

### Data protection and incident response
34. [Database connection exhaustion](database-connections.md)
35. [Backup restore drill](backup-restore-drill.md)
36. [Backup and restore verification](backup-restore-verification.md)
37. [Incident timeline](incident-timeline.md)
38. [Post-incident review](post-incident-review.md)
39. [Time drift response](time-drift-response.md)

## Operating principles

- Confirm impact and scope before changing anything.
- Capture current state and relevant logs before remediation.
- Prefer reversible, minimal changes; avoid blind restarts and broad permission changes.
- Validate the user-facing service after every change.
- Record timestamps, commands, evidence, decisions, and follow-up work.
- Use a maintenance window and an approved rollback plan for production changes.
- Treat commands that alter routing, storage, firewall rules, package state, or kernel settings as potentially disruptive.
- Never run destructive recovery commands until the device, mount, backup, and rollback path have been verified.
