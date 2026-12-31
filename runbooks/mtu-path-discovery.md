# MTU and Path MTU Discovery

## Trigger
Small requests work but large transfers, VPN traffic, or TLS sessions stall.

## Inspect interface MTU

```bash
ip -d link show
ip route get DESTINATION_IP
tracepath DESTINATION_IP
```

If permitted, test packet sizes with the platform's ping implementation and its do-not-fragment option. Confirm the syntax with `man ping`; flags differ across implementations.

## Diagnose
Check tunnel overhead, VLANs, VPN paths, cloud overlay networks, ICMP filtering and asymmetric routes. Compare working and failing packet sizes and directions.

## Remediation
Use the network design's approved MTU/MSS settings. Make a scoped change on the correct interface or tunnel only after confirming every segment's supported MTU.

## Verify
Repeat transfer tests, path-MTU checks and application requests. Ensure the fix does not reduce throughput or break other paths.

## Safety
Do not globally lower MTU as a guess. Record original values and prepare rollback before changing a remote interface.