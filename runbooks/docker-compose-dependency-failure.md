# Docker Compose Dependency Failure Runbook

## Purpose
Diagnose a service that cannot start because a dependency is unavailable or unhealthy. This is a reference procedure; run commands only in an environment you are authorized to operate.

## Symptoms
- Application logs show connection refused, DNS lookup failure, or authentication errors.
- A dependent container repeatedly restarts.
- Compose reports a dependency as unhealthy or never reaches the expected state.

## 1. Establish the current state
```bash
docker compose ps
docker compose config --services
docker compose logs --since=15m --tail=200 <service>
docker compose logs --since=15m --tail=200 <dependency>
```
Record the timestamp, affected service, dependency, and first causal error. Avoid restarting everything before collecting evidence.

## 2. Check health and connectivity
```bash
docker inspect --format '{{json .State.Health}}' <dependency-container>
docker inspect --format '{{json .NetworkSettings.Networks}}' <service-container>
docker inspect --format '{{json .NetworkSettings.Networks}}' <dependency-container>
```
Confirm both containers share the intended Compose network. From the application container, test the dependency by its Compose service name and configured port.

## 3. Review common causes
- Dependency process is not listening on the expected port.
- Application uses localhost instead of the Compose service name.
- Healthcheck tests the wrong command, port, or credentials.
- Credentials or database name differ between services.
- Startup timing is mistaken for readiness.

## 4. Recovery
Correct the smallest confirmed configuration issue. Validate the rendered configuration before applying it:
```bash
docker compose config
```
Recreate only the affected service when appropriate:
```bash
docker compose up -d --no-deps <service>
docker compose ps
docker compose logs --since=5m --tail=100 <service>
```
Do not delete volumes or run database initialization commands as a troubleshooting shortcut.

## 5. Verify and close
Confirm the dependency is healthy, the application can reach it, and a representative read-only health/API check succeeds. Record the root cause, change, verification evidence, and any follow-up monitoring.

## Escalate when
Data integrity may be affected, the dependency repeatedly fails after a scoped fix, or recovery would require destructive storage changes.
