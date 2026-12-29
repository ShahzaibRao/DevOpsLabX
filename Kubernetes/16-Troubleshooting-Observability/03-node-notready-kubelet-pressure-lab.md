# Node NotReady, Kubelet aur Pressure Conditions

## Concept
Pod theek hai lekin node hi NotReady hai, to masla kubelet ka hai. Node ki conditions parho, Ready, MemoryPressure, DiskPressure aur PIDPressure. Pressure True ho to kubelet Pods evict karna shuru kar deta hai taake node zinda rahe.

Hamare cluster par node conditions mein saari pressure conditions False aur Ready True theen, ye sehatmand node ki shakal hai. Jab node NotReady ho, pehle kubectl describe node, phir node par ja kar systemctl status kubelet aur journalctl -u kubelet, wahan certificate expire, containerd band, ya CNI fail, asal wajah likhi hoti hai.

## YAML
```yaml
# node conditions dekhne ke liye YAML nahi chahiye
```

## Lab — copy-paste commands, exact outputs
[Dev Machine + Worker Node]
```bash
kubectl get nodes
kubectl describe node node-01 | grep -A6 Conditions
# Worker Node par:
systemctl status kubelet
journalctl -u kubelet --no-pager -n 50
df -h; free -m
```

Output:
```
Conditions:
  MemoryPressure   False
  DiskPressure     False
  PIDPressure      False
  Ready            True
```

## Notes
Asal capture: node conditions pressure False, Ready True. journalctl commands asal node commands hain.
