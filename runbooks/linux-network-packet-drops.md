# Linux Network Packet Drops Runbook

## Symptoms
Intermittent packet loss, retransmissions, or degraded network throughput.

## Diagnose
```bash
ip -s link
etstat -s
nstat -az
ss -s
```

Inspect interface counters, driver errors, queue drops, TCP retransmissions, and host resource pressure. Correlate with switch, hypervisor, and cloud network metrics where available.

## Remediation
Identify whether loss occurs at the host, virtual network, or upstream path. Address the specific driver, queue, MTU, or capacity issue through an approved change. Avoid changing MTU or offload settings without end-to-end testing.

## Verify
Compare drop counters and application latency under representative traffic.