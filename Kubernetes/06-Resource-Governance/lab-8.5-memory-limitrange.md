# Memory-Only LimitRange Aur OOM Ka Khatra

Purani file sirf memory par LimitRange lagati hai, units samjhati hai (Mi matlab 1024 wali ginati) aur OOM test karwati hai. Asal capture mein memory limit 50Mi par container OOMKilled hua exit code 137 ke saath. CPU se farq yaad rakho: CPU limit throttling karta hai, memory limit container ko maar deta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `8.5 K8s_Memory_LimitRange.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [03-limitrange-defaults-lab.md](../08-Resource-Governance/03-limitrange-defaults-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: LimitRange
metadata: {name: memory-limit-range, namespace: gov}
spec:
  limits:
  - type: Container
    default: {memory: 256Mi}
    defaultRequest: {memory: 128Mi}
    min: {memory: 64Mi}
    max: {memory: 512Mi}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f memory-limitrange.yaml && kubectl run no-memory-pod -n gov --image=nginx:alpine --restart=Never
```

Output:

```
limitrange/memory-limit-range created
pod/no-memory-pod created
```

Matlab: Memory default lag jayega.

## Step 2 — Command (Dev Machine)

```bash
kubectl get pod no-memory-pod -n gov -o jsonpath='{.spec.containers[0].resources}'
```

Output:

```
{"limits":{"memory":"256Mi"},"requests":{"memory":"128Mi"}}
```

Matlab: Default memory mil gayi.

## Step 3 — Command (Dev Machine)

```bash
kubectl get pod oom-pod && kubectl describe pod oom-pod | grep -A2 'Last State'
```

Output:

```
oom-pod   0/1   OOMKilled   1 (4s ago)   15s
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
```

Matlab: 50Mi limit par memory khane wala container mara, exit code 137 OOM ki pehchan hai. Ye asal capture hai.

## Audit note

Gap tha: memory units ki tafseel. Script mein add kar di hai.
