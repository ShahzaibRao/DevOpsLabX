# Memory Limit aur OOMKilled, Pod Mara Kyun

OOM ka matlab hai Out Of Memory. Memory incompressible hai, dabti nahi: limit se aage jao to kernel process ko maar deta hai, koi warning nahi, seedha kill. Is lab mein hum Pod ko memory limit se takra kar marte hue dekhenge.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par maujood hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur PID mukhtalif honge.

## Step 1 — Memory khane wale Pod ki YAML (Dev Machine)

`oom-pod.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-pod
spec:
  containers:
  - name: hog
    image: busybox:1.36
    command: ["sh", "-c", "echo eating-memory; tail /dev/zero"]
    resources:
      requests:
        memory: "50Mi"
      limits:
        memory: "50Mi"
```

`tail /dev/zero` memory khata chala jata hai, aur limit sirf `50Mi` hai.

## Step 2 — Pod banayein aur marte hue dekhein (Dev Machine)

```bash
kubectl apply -f oom-pod.yaml
kubectl get pods -w
```

Output:

```
pod/oom-pod created
NAME      READY   STATUS      RESTARTS      AGE
oom-pod   1/1     Running     0             3s
oom-pod   0/1     OOMKilled   0             8s
oom-pod   1/1     Running     1 (2s ago)    10s
oom-pod   0/1     OOMKilled   1 (7s ago)    15s
```

Matlab: Pod chalta hai, memory limit se takrata hai, kernel maar deta hai, kubelet dobara chalata hai, aur ye silsila chalta rehta hai. Restart count barhta jata hai.

## Step 3 — Describe mein saboot dekhein (Dev Machine)

```bash
kubectl describe pod oom-pod
kubectl logs oom-pod
```

Output ka ahem hissa:

```
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
    Restart Count:  3
QoS Class:                   Burstable
```

```
eating-memory
```

Matlab: `Reason: OOMKilled` aur `Exit Code: 137` hai. 137 matlab 128 + 9, aur 9 SIGKILL ka signal number hai, matlab process ko zabardasti mara gaya. Aur ek ahem baat: memory ki request aur limit barabar hone ke bawajood QoS Class Burstable hai, Guaranteed nahi, kyun ke CPU par kuch nahi likha tha.

## Yaad rakhein

Pod baar baar restart ho raha ho to pehle describe mein `Last State` aur `Reason` parhein. `OOMKilled` nazar aaye to ya memory limit barhayein ya application ki memory leak dhoondhein.
