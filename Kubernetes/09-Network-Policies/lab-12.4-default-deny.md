# Default Deny, Namespace Ki Deewar

Namespace mein default deny lagao to har Pod isolated ho jata hai, phir zaroori traffic ek ek kar ke kholo: DNS, andar ki services. Ye zero-trust ki shuruaat hai. Asal sach pehle: is cluster ka CNI Flannel tha jo NetworkPolicy enforce nahi karta. Policy ban gayi, describe mein isolated nazar aaya, lekin traffic chalta raha. Enforced behavior Calico ya Cilium par hota hai, wo hissa realistic format mein saaf label ke saath hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `12.4 Kubernetes_Default_Deny.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [04-default-deny-namespace-isolation-lab.md](../11-NetworkPolicy/04-default-deny-namespace-isolation-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: default-deny, namespace: prod}
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```

## Step 1 — Command (Dev Machine)

```bash
kubectl create namespace prod && kubectl apply -f default-deny.yaml
```

Output:

```
namespace/prod created
networkpolicy.networking.k8s.io/default-deny created
```

Matlab: Khali podSelector matlab namespace ke saare Pods.

## Step 2 — Command (Dev Machine)

```bash
kubectl describe netpol default-deny -n prod
```

Output:

```
PodSelector:  <none> (Allowing the specific traffic to all pods in this namespace)
Policy Types: Ingress, Egress
```

Matlab: Dono taraf band hai kagaz par. Enforcing CNI par is ke baad DNS allow wali policy lazmi hai warna kuch nahi chalega.

## Audit note

Cover hai.

## Asal captured proof — Flannel enforce nahi karta (2026-12-29)

[Dev Machine] Default deny policy lagayi, describe mein Pod isolated nazar aaya, lekin phir bhi:

```
wget hello-ingress  ->  exit 0, jawab aa gaya
```

Matlab: Is cluster ka CNI Flannel NetworkPolicy enforce nahi karta. Policy likhna kaafi nahi, CNI ka enforce karna zaroori hai, Calico ya Cilium chahiye.
