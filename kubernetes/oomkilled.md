# OOMKilled Runbook

## Symptoms

- Pod restarting
- Exit code 137
- OOMKilled state

## Root Cause

Container exceeded memory limits.

## Investigation Steps

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>