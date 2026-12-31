# Production Runbooks

Practical, safety-first procedures that extend the hands-on labs. These are reference procedures, not evidence that every scenario has been executed on a production system.

## Runbooks

1. [Service restart and validation](service-restart.md)
2. [CPU saturation](cpu-saturation.md)
3. [Memory pressure](memory-pressure.md)
4. [Load average investigation](load-average.md)
5. [OOM investigation](oom-investigation.md)
6. [Inode exhaustion](inode-exhaustion.md)
7. [Deleted but open files](deleted-open-files.md)
8. [DNS resolution failures](dns-resolution.md)
9. [TLS certificate expiry](tls-certificate-expiry.md)
10. [HTTP 502 and 504 errors](http-502-504.md)
11. [Database connection exhaustion](database-connections.md)
12. [Mount and filesystem checks](mount-filesystem.md)
13. [ACL and permission diagnosis](acl-permissions.md)
14. [sudoers safe changes](sudoers-safe-changes.md)
15. [SSH security audit](ssh-security-audit.md)
16. [Firewall change planning](firewall-change-plan.md)
17. [Backup restore drill](backup-restore-drill.md)
18. [Incident timeline](incident-timeline.md)
19. [Post-incident review](post-incident-review.md)

## Operating principles

- Confirm impact and scope before changing anything.
- Capture current state and relevant logs before remediation.
- Prefer reversible, minimal changes; avoid blind restarts and broad permission changes.
- Validate the user-facing service after every change.
- Record timestamps, commands, evidence, decisions, and follow-up work.
- Use a maintenance window and an approved rollback plan for production changes.
