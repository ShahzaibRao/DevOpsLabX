# hostNetwork, hostPID, Privileged Khatra aur RuntimeClass

## Concept
Ab woh teen settings jo container ki deewar gira deti hain. hostNetwork true karne se Pod node ka network istemal karta hai, apna alag network namespace nahi banta. hostPID true karne se container node ke saare processes dekh sakta hai. Aur privileged true karne se container ko taqreeban host jitni taqat mil jati hai, devices tak pohanch samait.

Lab mein hostNetwork aur hostPID wala Pod chalaya. Andar hostname node ka aaya, IP node ka aaya, aur process list mein systemd, kubelet aur containerd nazar aaye. Yani container naam ka tha, asal mein woh node ke andar khara tha. Production mein ye settings sirf un khaas system Pods ke liye hain jinhein waqai zaroorat ho, aam application ke liye kabhi nahi.

## YAML
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: host-pod
spec:
  hostNetwork: true
  hostPID: true
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "3600"]
---
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl apply -f host-pod.yaml
kubectl exec host-pod -- hostname
kubectl exec host-pod -- ip addr
kubectl exec host-pod -- ps aux
```
Exact captured result: hostname node ka, IP node ka, processes mein systemd, kubelet, containerd nazar aaye.

## Notes
Asal capture: hostNetwork/hostPID Pod mein node hostname, node IP, host processes systemd/kubelet/containerd. gVisor har cluster par maujood nahi hota, RuntimeClass sirf tab kaam kare gi jab node par runtime installed ho.
