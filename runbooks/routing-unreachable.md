# Routing Unreachable

## Trigger
A host cannot reach a destination subnet or receives network/host unreachable errors.

## Capture current state

```bash
ip -br address
ip route show table all
ip rule show
ip route get DESTINATION_IP
ip neigh show
```

## Isolate the path
Test the local gateway, then a known address in the destination network, then the destination service port. Use `tracepath` or an approved traceroute only within authorized networks.

## Diagnosis
Check missing or competing default routes, policy-routing rules, VPN routes, overlapping CIDRs, stale neighbor entries, and upstream route/security policy. Compare with a known-good host in the same subnet.

## Safe remediation
Change only the route that has been confirmed incorrect, through the host's network manager or cloud network control plane. Record the old route and an out-of-band rollback path before changing remote access routes.

## Verify
Repeat `ip route get`, test the intended path, and confirm application-level connectivity. Check that unrelated subnets remain reachable.

## Safety
Do not flush all routes or replace the default route during a remote session without console recovery.