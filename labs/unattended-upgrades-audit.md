# Unattended Upgrades Audit

## Objective
Understand whether automatic package updates are configured and how their activity is logged.

## Inspect state

```bash
systemctl status unattended-upgrades --no-pager
systemctl list-timers --all | grep -Ei 'apt|upgrade'
apt-config dump | grep -i -E 'Periodic|Unattended'
grep -R -n 'Unattended-Upgrade' /etc/apt/apt.conf.d 2>/dev/null
```

Some systems use APT timers rather than a dedicated long-running service.

## Review history

```bash
ls -lah /var/log/unattended-upgrades/ 2>/dev/null
grep -h -E 'Packages that will be upgraded|All upgrades installed|ERROR' /var/log/unattended-upgrades/* 2>/dev/null
```

Read only logs you are authorized to access; redact sensitive package or host details before sharing.

## Questions to answer
- Are security updates enabled?
- Are automatic reboots configured?
- Is there an approved maintenance window?
- Are update failures monitored?
- Is rollback or recovery documented?

## Safety
Do not enable automatic upgrades or trigger package installation during an audit.

## Completion criteria
Document the effective configuration, timers, recent outcome and any operational gap.