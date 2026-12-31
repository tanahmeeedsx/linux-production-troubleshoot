# Kubernetes CrashLoopBackOff

## Purpose
Investigate a workload repeatedly crashing after container start.

## 1. Capture workload state
```bash
kubectl get pods -n NAMESPACE -o wide
kubectl describe pod POD -n NAMESPACE
kubectl get events -n NAMESPACE --sort-by=.lastTimestamp
```
Record owner workload, node, restart count, last termination reason, exit code, and probe events.

## 2. Inspect current and previous logs
```bash
kubectl logs POD -n NAMESPACE -c CONTAINER --tail=200
kubectl logs POD -n NAMESPACE -c CONTAINER --previous --tail=200
```
Previous logs are often essential because the current container may have just restarted.

## 3. Check configuration
Review image tag, command/args, ConfigMaps, Secret references, mounted volumes, service account permissions, resource requests/limits, and startup/readiness/liveness probes. Do not print Secret values into tickets.

## 4. Recover
Correct the root cause in the deployment source, then roll out through the approved pipeline. If a recent release caused the crash, use the established rollback procedure. Avoid deleting pods repeatedly without addressing the controller's desired state.

## 5. Verify
Watch rollout status, restart count, events, and application readiness:
```bash
kubectl rollout status deployment/DEPLOYMENT -n NAMESPACE
kubectl get pods -n NAMESPACE -w
```

**Safety:** Do not edit live resources as an undocumented permanent fix; reconcile changes in Git/IaC.