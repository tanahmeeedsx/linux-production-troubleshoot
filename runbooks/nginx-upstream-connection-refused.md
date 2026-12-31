# Nginx Upstream Connection Refused Runbook

## Symptoms
Nginx returns 502 and error logs contain `connect() failed (111: Connection refused)`.

## Diagnose
```bash
sudo nginx -t
sudo tail -n 100 /var/log/nginx/error.log
ss -lntp
systemctl status <application-service> --no-pager
```

Confirm the configured upstream address/port, service bind address, container port publishing, and network namespace. Check whether the backend is listening before changing Nginx.

## Remediation
- Start or repair the backend service if it is unexpectedly stopped.
- Correct an upstream port/address mismatch after validating the deployment configuration.
- For containers, verify service DNS and network membership rather than hard-coding ephemeral container IPs.
- Reload Nginx only after `nginx -t` succeeds.

## Verify
Request the health endpoint through the proxy and inspect error rate and backend logs. Preserve logs and timestamps for incident review.