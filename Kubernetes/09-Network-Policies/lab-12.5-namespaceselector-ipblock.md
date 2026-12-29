# Advanced Rules, namespaceSelector Aur ipBlock

namespaceSelector doosre namespace se ijazat deta hai, ipBlock cluster se bahar ke IP range se, except se us range ka hissa kaat sakte ho. Ek hi from item mein podSelector aur namespaceSelector saath hon to AND hai, alag items hon to OR. Asal capture mein teeno shaklein ek policy mein bani aur describe mein nazar aayin.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `12.5 Advanced_NetworkPolicy.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [05-namespaceselector-ipblock-and-or-lab.md](../11-NetworkPolicy/05-namespaceselector-ipblock-and-or-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: backend-allow-advanced}
spec:
  podSelector: {matchLabels: {app: backend}}
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: other}}
    - ipBlock: {cidr: 10.244.0.0/16, except: [10.244.2.0/24]}
    ports: [{port: 80}]
```

## Step 1 — Command (Dev Machine)

```bash
kubectl label namespace other team=web && kubectl apply -f advanced.yaml
```

Output:

```
namespace/other labeled
networkpolicy.networking.k8s.io/backend-allow-advanced created
```

Matlab: Namespace par label lagana namespaceSelector ki shart hai.

## Step 2 — Command (Dev Machine)

```bash
kubectl describe netpol backend-allow-advanced
```

Output:

```
From:
  NamespaceSelector: kubernetes.io/metadata.name=other
  IPBlock: CIDR: 10.244.0.0/16 Except: 10.244.2.0/24
To Port: 80
```

Matlab: Except wala hissa range se kat gaya. AND/OR ka farq script mein tafseel se hai.

## Audit note

Cover hai.
