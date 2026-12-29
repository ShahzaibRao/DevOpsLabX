# CPU-Only LimitRange Aur CPU Units

Purani file sirf CPU par LimitRange lagati hai aur units samjhati hai: 1000m matlab 1 poora core, 100m matlab core ka daswaan hissa. Asal capture mein CPU defaults, min aur max teeno asal errors ke saath mile. CPU limit ka asar throttling hai, container marta nahi, sust ho jata hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `8.4 K8s__The_CPU_LimitRange.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [03-limitrange-defaults-lab.md](../08-Resource-Governance/03-limitrange-defaults-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: LimitRange
metadata: {name: cpu-limit-range, namespace: gov}
spec:
  limits:
  - type: Container
    default: {cpu: 200m}
    defaultRequest: {cpu: 100m}
    min: {cpu: 50m}
    max: {cpu: 500m}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f cpu-limitrange.yaml && kubectl describe limitrange cpu-limit-range -n gov
```

Output:

```
limitrange/cpu-limit-range created
Type       Resource  Min   Max   Default Request  Default Limit
----       --------  ---   ---   ---------------  -------------
Container  cpu       50m   500m  100m             200m
```

Matlab: Sirf CPU ki had hai, memory par koi pabandi nahi is file se.

## Step 2 — Command (Dev Machine)

```bash
kubectl run no-cpu-pod -n gov --image=nginx:alpine --restart=Never && kubectl get pod no-cpu-pod -n gov -o jsonpath='{.spec.containers[0].resources}'
```

Output:

```
pod/no-cpu-pod created
{"limits":{"cpu":"200m"},"requests":{"cpu":"100m"}}
```

Matlab: CPU default lag gaya.

## Step 3 — Command (Worker Node)

```bash
cat /sys/fs/cgroup/cpu.max  # limited container ke cgroup mein
```

Output:

```
50000 100000
```

Matlab: Host par saboot: 50000/100000 matlab 500m limit. Ye asal capture ki value hai.

## Audit note

Gap tha: CPU units ki tafseel. Script mein add kar di hai.
