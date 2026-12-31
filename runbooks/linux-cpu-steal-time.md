# Linux CPU Steal Time Runbook

## Symptoms
A virtual machine shows poor application performance despite modest guest CPU usage.

## Diagnose
```bash
mpstat -P ALL 1 5
vmstat 1 5
top
```

Observe `%steal` over time and correlate with CPU run queue, workload latency, and neighboring host/provider signals. A short spike alone may not indicate a sustained issue.

## Remediation
Confirm workload sizing and instance family suitability. Escalate persistent host contention through the cloud provider's support path or migrate using an approved procedure. Avoid assuming application code is the cause.

## Verify
Compare steal time and service latency after remediation.