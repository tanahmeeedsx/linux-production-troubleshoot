# HTTP Health Check Failure

## Trigger
A load balancer or monitoring system marks an application unhealthy.

## Inspect the exact check
Record scheme, host header, path, port, expected status, timeout, source network and check interval.

```bash
curl -sv --connect-timeout 3 --max-time 10 http://127.0.0.1:PORT/health
ss -lntp
systemctl status SERVICE --no-pager
journalctl -u SERVICE --since "20 minutes ago" --no-pager
```

## Diagnose
Test locally and from the health-check network. Compare readiness versus liveness semantics, authentication requirements, host routing, dependencies and response latency.

## Remediation
Fix the actual dependency or endpoint behavior. Do not weaken the health check merely to make the dashboard green.

## Verify
Confirm the configured checker receives the expected response from its own network path and that the service is not reporting ready before it can serve traffic.

## Safety
Avoid exposing detailed internal diagnostics on a public health endpoint.