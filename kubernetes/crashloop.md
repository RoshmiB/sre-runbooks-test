# CrashLoopBackOff Runbook

## Symptoms
- **Pod status**: `CrashLoopBackOff`
- **Frequent** container restarts
- **Readiness/Liveness** probe failures

## Root Cause
**Application startup failure**. The container process exits immediately after starting, often due to **misconfiguration** or **missing dependencies**.

## Investigation Steps
```bash
# View logs from the failed container instance
kubectl logs <pod-name> --previous

# Check pod events and lifecycle status
kubectl describe pod <pod-name>

# Validate environment variables and volume mounts
kubectl get pod <pod-name> -o yaml
```

## Resolution
- **Check Logs**: Identify specific errors like **"Connection Refused"** or **"Missing File"**.
- **Validate Environment**: Ensure all **environment variables** and **secrets** are correctly mapped.
- **Fix Config**: Update the **Deployment manifest** with the corrected parameters.

## Prevention
- **Improve Startup Health Checks**: Adjust `initialDelaySeconds` and `failureThreshold` on probes.
- **Init Containers**: Use **init containers** to ensure databases or APIs are reachable before the app starts.

