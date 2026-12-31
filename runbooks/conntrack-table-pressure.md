# Connection Tracking Table Pressure

## Trigger
New connections fail intermittently, often with kernel messages about conntrack table exhaustion.

## Inspect

```bash
sudo conntrack -S
sysctl net.netfilter.nf_conntrack_count
sysctl net.netfilter.nf_conntrack_max
sudo journalctl -k --since "1 hour ago" | grep -i conntrack
```

The conntrack utility may not be installed. Do not install it on a production host without approval.

## Diagnose
Compare current count with the configured maximum over time. Identify connection churn, abnormal retries, NAT workloads and long-lived states. Check whether the host is actually using conntrack for the affected traffic.

## Recovery
Identify the workload creating excessive state. Correct retry storms, connection leaks or traffic patterns first. Any capacity change must follow platform sizing guidance and account for kernel memory.

## Verify
Monitor count trend, kernel warnings and successful new connections. Confirm memory remains healthy.

## Safety
Do not flush the entire conntrack table; that can disrupt active sessions. Never increase limits without understanding memory impact.