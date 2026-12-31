# Docker Storage Pressure

## Purpose
Investigate host disk pressure caused by container images, writable layers, logs, or volumes.

## 1. Measure before cleanup
```bash
df -hT
df -ih
docker system df -v
docker ps -a --size
```
Identify the affected filesystem and largest consumers. Check whether Docker's data root is on the constrained mount.

## 2. Identify safe candidates
Review stopped containers, dangling/unused images, build cache, oversized container logs, and volumes. Confirm ownership and retention requirements with service owners. A volume may contain the only copy of application data.

## 3. Plan cleanup
Prefer application log rotation and a reviewed retention policy. Remove only individually verified unused objects under change control. Do not use broad prune commands as an incident reflex.

## 4. Validate
Recheck block and inode usage, Docker daemon health, container status, and application behavior. Confirm that persistent volumes remain mounted and data is accessible.

**Safety:** Never delete files directly from Docker's data directory. Do not run `docker system prune --volumes` without explicit data-owner approval and a verified backup.