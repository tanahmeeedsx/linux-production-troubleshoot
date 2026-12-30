# Firewall Troubleshooting

**Date:** 2026-12-30

## Objective
Inspect host firewall state, listening services, and the distinction between UFW and Docker-managed packet-filter rules.

## Checks and findings
- `ufw status numbered`: **Status: inactive**; no active UFW rules were listed.
- UFW service was active while filtering was inactive. The nftables service itself was inactive.
- Earlier inspection showed Docker-managed iptables-nft forwarding chains. The host INPUT policies inspected with iptables/ip6tables were ACCEPT.
- Listening sockets included Nginx on port 80 and SSH on port 2222 on all interfaces. PostgreSQL (5432), CUPS (631), and the grok exporter (9144) were bound to loopback.
- Docker forwarding policy and host INPUT policy are separate concerns; an inactive UFW status does not mean Docker has no packet-filter rules.

## Outcome
No firewall changes were made. Host-level inbound filtering by UFW was not enabled during this inspection. Network perimeter controls may still exist upstream.
