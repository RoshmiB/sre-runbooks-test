# NodeNotReady Runbook

## Symptoms
- **Node status**: `NotReady`
- **Pods status**: `Unknown` or `NodeLost`
- **Scheduling**: New pods cannot be scheduled to the affected node

## Root Cause
**Kubelet or node resource issue**. This is typically caused by the **Kubelet service** crashing, or the node experiencing extreme **resource pressure** (CPU/Memory/Disk).

## Investigation Steps
```bash
# Check the status of all nodes
kubectl get nodes

# Inspect node events and conditions
kubectl describe node <node-name>

# SSH into the node and check Kubelet status
systemctl status kubelet

# Check node system logs
journalctl -u kubelet -f
```

## Resolution
- **Restart Kubelet**: Run `systemctl restart kubelet` on the affected node to restore communication.
- **Verify Node Health**: Check for **DiskPressure**, **MemoryPressure**, or **PIDPressure** in the node description.
- **Clear Resources**: If the node is unresponsive, manually terminate orphaned processes or clear disk space (e.g., `docker system prune`).

## Prevention
- **Monitor Node Resource Pressure**: Set up alerts for high **CPU/Memory/Disk** utilization before they reach critical thresholds.
- **Resource Quotas**: Implement **ResourceQuotas** and **LimitRanges** to prevent individual pods from starving the node.
