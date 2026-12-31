# Container Healthcheck Failure

## Purpose
Diagnose a container marked unhealthy even when its process is running.

## 1. Inspect health state
```bash
docker inspect --format '{{json .State.Health}}' CONTAINER
docker inspect --format '{{.Config.Healthcheck}}' CONTAINER
docker logs --tail 100 CONTAINER
```
Review recent healthcheck exit codes and output.

## 2. Validate the check
Confirm the expected command, executable, path, port, protocol, timeout, interval, and start period. Execute an equivalent check inside the container only if the image includes the required tool.

## 3. Separate app health from probe health
Test the application locally from the container network. Check whether the endpoint depends on optional services, authentication, DNS, or startup warm-up. A probe should represent readiness without being unnecessarily fragile.

## 4. Correct and verify
Fix the application or probe configuration through source control and normal deployment. Avoid weakening the probe merely to make the status green. Verify healthy transitions and a real user-facing request.

**Safety:** Do not disable healthchecks to hide an unresolved application failure.