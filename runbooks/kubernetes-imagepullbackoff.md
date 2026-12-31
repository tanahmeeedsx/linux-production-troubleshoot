# Kubernetes ImagePullBackOff

## Purpose
Diagnose a pod that cannot download its container image.

## 1. Confirm the event
```bash
kubectl describe pod POD -n NAMESPACE
kubectl get pod POD -n NAMESPACE -o jsonpath='{.spec.containers[*].image}'
```
Read the exact event message: not found, unauthorized, rate limited, TLS, DNS, or network errors require different fixes.

## 2. Validate image reference
Check registry hostname, repository path, tag/digest, architecture, and whether the image exists. Prefer immutable digests for controlled releases.

## 3. Check registry access
Verify imagePullSecrets are referenced in the correct namespace and service account. Confirm secret type and registry permissions without exposing credentials. Check node DNS, outbound connectivity, proxy, CA trust, and registry rate limits.

## 4. Remediate
Correct the image reference or rotate credentials through the approved secret-management workflow. Do not copy long-lived registry passwords into manifests or shell history.

## 5. Verify
Observe a successful pull and pod startup. Confirm the workload is using the intended image digest.

**Safety:** Never make a private image public as a workaround for authentication failure.