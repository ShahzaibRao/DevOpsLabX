# LimitRange, Default Aur Enforced Had

LimitRange ek container ki had hai: jo resources na de usay default mil jata hai, jo had se bahar jaye wo reject ho jata hai. Asal capture mein bina resources wala Pod defaults ke saath bana, max se zyada aur min se kam dono reject hue.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `8.3 K8s_LimitRange_Rulebook.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [03-limitrange-defaults-lab.md](../08-Resource-Governance/03-limitrange-defaults-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: LimitRange
metadata: {name: gov-limits, namespace: gov}
spec:
  limits:
  - type: Container
    default: {cpu: 200m, memory: 256Mi, ephemeral-storage: 200Mi}
    defaultRequest: {cpu: 100m, memory: 128Mi, ephemeral-storage: 100Mi}
    min: {cpu: 50m, memory: 64Mi}
    max: {cpu: 500m, memory: 512Mi, ephemeral-storage: 500Mi}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f limitrange.yaml && kubectl run p1 -n gov --image=nginx:alpine --restart=Never
```

Output:

```
limitrange/gov-limits created
pod/p1 created
```

Matlab: Bina resources wala Pod ban gaya.

## Step 2 — Command (Dev Machine)

```bash
kubectl get pod p1 -n gov -o jsonpath='{.spec.containers[0].resources}'
```

Output:

```
{"limits":{"cpu":"200m","ephemeral-storage":"200Mi","memory":"256Mi"},"requests":{"cpu":"100m","ephemeral-storage":"100Mi","memory":"128Mi"}}
```

Matlab: Defaults khud lag gaye, yehi LimitRange ka pehla kaam hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl apply -f too-big-limit.yaml  # cpu limit: 2
```

Output:

```
Error from server (Forbidden): pods "too-big-limit" is forbidden: maximum cpu usage per Container is 500m, but limit is 2
```

Matlab: Max se bahar gaya to reject.

## Step 4 — Command (Dev Machine)

```bash
kubectl apply -f too-small.yaml  # cpu request: 10m
```

Output:

```
Error from server (Forbidden): pods "too-small" is forbidden: minimum cpu usage per Container is 50m, but request is 10m
```

Matlab: Min se kam bhi reject. Had dono taraf hai.

## Audit note

Cover hai.
