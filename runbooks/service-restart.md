# Controlled Service Restart

## When to use
Use only when evidence indicates a service process is unhealthy and a restart is an approved remediation. A restart can interrupt active requests and may hide the original failure.

## Before action
```bash
date -Is
systemctl status nginx --no-pager
systemctl show nginx -p ActiveState -p SubState -p MainPID -p NRestarts
journalctl -u nginx --since "-30 min" --no-pager
ss -lntp
```

Replace `nginx` with the actual unit. Check dependencies, recent deployments, configuration changes, and whether the service is managed by a container or orchestrator.

## Validate configuration and restart
For Nginx, validate before any restart:
```bash
sudo nginx -t
sudo systemctl restart nginx
```
Do not copy this command blindly to unrelated services. Use the service's documented validation command.

## Verify
```bash
systemctl is-active nginx
systemctl status nginx --no-pager
journalctl -u nginx --since "-5 min" --no-pager
curl -fsS -o /dev/null -w 'HTTP %{http_code} in %{time_total}s\n' http://127.0.0.1/
```

Check the actual application health endpoint and an external path where appropriate. Confirm error rate and latency return to baseline.

## Rollback / escalation
If restart fails, capture status and logs; do not loop repeated restarts. Restore the last known-good configuration only through the approved change process. Escalate if dependencies, data integrity, or customer impact are unclear.
