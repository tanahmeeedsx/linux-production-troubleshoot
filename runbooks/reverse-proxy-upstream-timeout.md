# Reverse Proxy Upstream Timeout

## Purpose
Diagnose a reverse proxy that accepts a request but waits too long for its upstream application. This is a reference procedure; adapt commands to the actual proxy and service.

## 1. Establish impact
- Record the affected hostname, route, start time, client location, and whether all or only some requests fail.
- Compare a failing route with a known healthy route.
- Check whether the issue is intermittent, load-dependent, or limited to one backend.

## 2. Inspect proxy evidence
For Nginx, inspect the relevant server/location configuration and recent error log entries:
```bash
sudo nginx -t
sudo tail -n 100 /var/log/nginx/error.log
sudo journalctl -u nginx --since "15 minutes ago" --no-pager
```
Look for upstream timeout messages, upstream address, request URI, and request duration. Redact tokens and personal data before sharing logs.

## 3. Test the upstream directly
From the proxy host, use the configured upstream address and a safe health endpoint:
```bash
curl -sS -o /dev/null -w 'code=%{http_code} connect=%{time_connect}s total=%{time_total}s\n' http://127.0.0.1:8000/health
ss -lntp
```
Replace the address and path with the real upstream. A direct test helps separate proxy behavior from application latency.

## 4. Check resource and dependency pressure
```bash
uptime
free -h
vmstat 1 5
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head
```
Inspect application logs and dependency health (database, cache, external API). Do not assume increasing proxy timeouts fixes a slow or unhealthy application.

## 5. Remediate carefully
- Restore an unhealthy upstream or dependency using its approved service runbook.
- Roll back a recent application or configuration change if evidence links it to the incident.
- Change timeout values only after confirming the application’s expected response time and reviewing capacity implications.
- Validate configuration with `nginx -t` before any reload.

## 6. Verify and record
Repeat the same request from the proxy and client perspective. Record status code, latency, affected upstream, change, and rollback plan.

**Safety:** Do not restart every backend or raise timeouts blindly. Preserve logs and request identifiers before changing state.