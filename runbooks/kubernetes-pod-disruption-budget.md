# Kubernetes Pod Disruption Budget Runbook

## Purpose
Protect application availability during voluntary disruptions such as node drains and cluster maintenance.

## Pre-checks
- Confirm the affected namespace and workload.
- Inspect replicas and readiness: `kubectl get deploy,pods -n <namespace>`.
- Review existing budgets: `kubectl get pdb -n <namespace>`.

## Diagnosis
1. Describe the PDB: `kubectl describe pdb <name> -n <namespace>`.
2. Check selector labels against the target pods.
3. Compare `disruptionsAllowed`, healthy pods, and desired replicas.
4. Review rollout status before maintenance.

## Safe remediation
- Restore unhealthy replicas before draining nodes.
- Correct selector mismatches only after confirming workload labels.
- Set `minAvailable` or `maxUnavailable` based on the service's availability objective.
- Avoid deleting a PDB just to unblock a drain.

## Verification
Recheck PDB status and application health after maintenance. Record the change, impact, and rollback plan.