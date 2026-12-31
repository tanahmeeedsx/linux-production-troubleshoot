# Firewall Change Planning

## Pre-change inventory
```bash
sudo ufw status verbose
sudo iptables -S
sudo ip6tables -S
sudo nft list ruleset
ss -lntup
ip route
```
Not every host uses all these tools. Determine whether rules are managed by UFW, nftables, firewalld, cloud security groups, containers, or configuration management.

## Plan
- Define source, destination, protocol, port, direction, and business reason.
- Identify management access and required health checks.
- Record current rules and expected resulting rules.
- Prepare rollback and an out-of-band access path.
- Apply least privilege; avoid flushing whole rulesets.

## Apply and verify
Use the host's authoritative firewall manager. Verify both IPv4 and IPv6 and test from the intended source network. Check container forwarding separately where relevant.

## Rollback
Use the pre-approved rollback if management access or service health is lost. Never apply a remote firewall change without a recovery path.
