# Packet Loss Investigation

## Trigger
Users report intermittent connections, slow requests, or dropped sessions.

## Establish a baseline

```bash
ip -s link
ping -c 20 -i 0.2 TARGET
mtr -rwzc 50 TARGET
ss -s
```

Use only approved destinations. If MTR is unavailable, use an approved traceroute alternative.

## Interpret carefully
- Compare loss at the final destination with intermediate hops.
- Routers may rate-limit or deprioritize diagnostic ICMP while forwarding traffic normally.
- Interface RX/TX errors and drops can indicate a local link or driver issue.
- Compare tests from multiple hosts and directions to isolate the segment.

## Correlate
Capture timestamps, route, interface counters, application errors and provider/network telemetry during the same window.

## Safety
Do not run high-rate probes or broad scans. Avoid declaring an intermediate hop faulty solely because it does not answer ICMP.

## Completion criteria
Identify the narrowest suspected segment and state what evidence is still missing.