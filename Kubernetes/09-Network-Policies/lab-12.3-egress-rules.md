# Egress Rules, Bahar Janay Par Pabandi Aur DNS

Egress policy Pod ke bahar janay ko bandhti hai. Sab se aam ghalti: sab band kar diya, DNS bhi band ho gaya, phir naam resolve hi nahi hotay. Isi liye DNS port 53 UDP aur TCP dono allow karna parta hai. Asal capture mein egress policy DNS aur backend dono allow kar ke bani.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `12.3 Kubernetes_Egress_Rules.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [03-egress-rules-dns-allow-lab.md](../11-NetworkPolicy/03-egress-rules-dns-allow-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: client-egress}
spec:
  podSelector: {matchLabels: {role: client}}
  policyTypes: [Egress]
  egress:
  - to:
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
    ports: [{port: 53, protocol: UDP}, {port: 53, protocol: TCP}]
  - to:
    - podSelector: {matchLabels: {app: backend}}
    ports: [{port: 80}]
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f egress.yaml && kubectl describe netpol client-egress
```

Output:

```
networkpolicy.networking.k8s.io/client-egress created
Allowing egress traffic:
  To Port: 53/UDP, 53/TCP (kube-system)
  To Port: 80 (app=backend)
```

Matlab: DNS aur backend dono ki ijazat hai, baaki sab band kagaz par.

## Step 2 — Command (Dev Machine)

```bash
kubectl exec client -- nslookup backend-svc
```

Output:

```
Name:      backend-svc.default.svc.cluster.local
Address:   10.108.62.49
```

Matlab: DNS chala. Enforcing CNI par DNS allow na ho to yehi pehle tootta hai.

## Audit note

Cover hai.
