# Ephemeral Port Exhaustion

## Trigger
Applications report connect failures such as address unavailable or cannot assign requested address.

## Inspect socket state

```bash
ss -s
ss -tan state time-wait
cat /proc/sys/net/ipv4/ip_local_port_range
ss -tanp
```

## Diagnose
Identify the source IP and destination tuple. Many connections to one destination can exhaust available source ports even when the overall host has ports available. Check NAT gateway limits, connection reuse, TIME_WAIT volume and application retry behavior.

## Remediation
Prefer connection pooling, keep-alive and bounded concurrency. Review port-range or TCP tuning only against workload requirements and platform guidance.

## Verify
Measure active connections and failed connects after the application-level correction. Confirm unrelated services remain healthy.

## Safety
Do not indiscriminately shorten TCP timeouts or enable unsafe socket-reuse settings. Capture baseline values and use a reviewed rollback plan.