# ResourceQuota, CPU Aur Memory Ki Had

Pod count ke ilawa quota CPU aur memory par bhi lagta hai, requests aur limits dono par. Asal capture mein quota ke Used/Hard numbers aur zyada mangne par exceeded quota error dono mile.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `8.2 Kubernetes_Resource_Quotas.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [02-resourcequota-cpu-memory-objects-lab.md](../08-Resource-Governance/02-resourcequota-cpu-memory-objects-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata: {name: team-quota, namespace: quota-demo}
spec:
  hard:
    requests.cpu: "500m"
    limits.cpu: "1"
    requests.memory: 512Mi
    limits.memory: 1Gi
```

## Step 1 — Command (Dev Machine)

```bash
kubectl create namespace quota-demo && kubectl apply -f quota.yaml
```

Output:

```
namespace/quota-demo created
resourcequota/team-quota created
```

Matlab: Quota lag gaya.

## Step 2 — Command (Dev Machine)

```bash
kubectl describe resourcequota team-quota -n quota-demo
```

Output:

```
Resource        Used   Hard
--------        ----   ----
limits.cpu      200m   1
limits.memory   256Mi  1Gi
requests.cpu    100m   500m
requests.memory 128Mi  512Mi
```

Matlab: Ek Pod ke baad Used itna hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl apply -f too-much.yaml  # requests/limits cpu: 2
```

Output:

```
Error from server (Forbidden): pods "too-much" is forbidden: exceeded quota: team-quota, requested: limits.cpu=2,requests.cpu=2, used: limits.cpu=200m,requests.cpu=100m, limited: limits.cpu=1,requests.cpu=500m
```

Matlab: Had se zyada manga to Pod bana hi nahi. Yaad rakho: quota namespace mein har Pod ko requests/limits dena lazmi kar deta hai, warna admission rok deta hai.

## Audit note

Cover hai.
