# Docker Container Restart Loop

## Purpose
Triage a container repeatedly exiting or restarting.

## 1. Identify the container
```bash
docker ps -a --no-trunc
docker inspect --format '{{.Name}} {{.State.Status}} exit={{.State.ExitCode}} oom={{.State.OOMKilled}} restarts={{.RestartCount}}' CONTAINER
```
Record image, command, restart policy, health state, and recent deployment changes.

## 2. Read evidence
```bash
docker logs --timestamps --tail 200 CONTAINER
docker inspect CONTAINER
docker events --since 30m
```
Protect secrets that may appear in environment variables or logs.

## 3. Check dependencies and limits
Inspect mounted files, permissions, DNS, network reachability, required secrets, memory/CPU limits, and dependency readiness. Check host pressure with `free -h`, `df -h`, and `journalctl -k`.

## 4. Recover
Correct the evidenced configuration or dependency issue. Roll back a bad image/configuration if appropriate. Avoid repeatedly restarting a container that will immediately fail again.

## 5. Validate
Confirm stable uptime, expected health status, successful dependency checks, and application-level requests. Watch restart count and logs after recovery.

**Safety:** Do not remove volumes or recreate containers with destructive volume flags during triage. Preserve container metadata and persistent data.