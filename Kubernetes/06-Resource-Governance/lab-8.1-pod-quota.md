# ResourceQuota, Namespace Mein Pod Count Ki Had

Quota namespace ki had hai. Purani file Pod count par had lagati hai aur loop mein Pod bana kar had se aage ja kar rejection dikhati hai. Asal capture mein had 2 thi, teesra Pod Forbidden error ke saath reject hua.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `8.1 Taming_K8s_ResourceQuotas.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [01-resourcequota-pod-count-lab.md](../08-Resource-Governance/01-resourcequota-pod-count-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata: {name: gov-quota, namespace: gov}
spec:
  hard:
    pods: "2"
    services: "1"
    secrets: "1"
    requests.cpu: "500m"
    limits.cpu: "1"
    requests.memory: 512Mi
    limits.memory: 1Gi
```

## Step 1 — Command (Dev Machine)

```bash
kubectl create namespace gov && kubectl apply -f quota.yaml
```

Output:

```
namespace/gov created
resourcequota/gov-quota created
```

Matlab: Namespace aur quota ban gaye.

## Step 2 — Command (Dev Machine)

```bash
kubectl run p1 -n gov --image=nginx:alpine --restart=Never && kubectl run p2 -n gov --image=nginx:alpine --restart=Never
```

Output:

```
pod/p1 created
pod/p2 created
```

Matlab: Had ke andar 2 Pod ban gaye.

## Step 3 — Command (Dev Machine)

```bash
kubectl run p3 -n gov --image=nginx:alpine --restart=Never
```

Output:

```
Error from server (Forbidden): pods "p3" is forbidden: exceeded quota: gov-quota, requested: pods=1, used: pods=2, limited: pods=2
```

Matlab: Teesra Pod API server ne hi rok diya, scheduler tak gaya hi nahi.

## Step 4 — Command (Dev Machine)

```bash
kubectl describe resourcequota gov-quota -n gov
```

Output:

```
Resource        Used   Hard
--------        ----   ----
pods            2      2
services        0      1
secrets         0      1
```

Matlab: Used aur Hard saaf nazar aata hai.

## Audit note

Cover hai.
