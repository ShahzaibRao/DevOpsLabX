# Ingress Rules, Sirf Frontend Ko Ijazat

Default deny ke baad sirf chune hue Pods ko ijazat do. Purani file frontend ko backend tak janay deti hai, tester ko nahi. Asal capture mein allow policy bani, describe mein rules nazar aaye, lekin Flannel ki wajah se stranger bhi chalta raha.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `12.2  Kubernetes_NetworkPolicy.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [02-ingress-rules-specific-pods-lab.md](../11-NetworkPolicy/02-ingress-rules-specific-pods-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: backend-allow-client}
spec:
  podSelector: {matchLabels: {app: backend}}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {matchLabels: {role: client}}
    ports: [{port: 80}]
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f allow.yaml && kubectl describe netpol backend-allow-client
```

Output:

```
networkpolicy.networking.k8s.io/backend-allow-client created
Allowing ingress traffic:
  From:
    PodSelector: role=client
  To Port: 80
```

Matlab: Sirf role=client walay Pods ko port 80 par ijazat hai, kagaz par.

## Step 2 — Command (Dev Machine)

```bash
kubectl exec stranger -- wget -qO- --timeout=3 http://backend-svc; echo exit:$?
```

Output:

```
<!DOCTYPE html>... 
exit:0
```

Matlab: Stranger bhi chal gaya kyun ke CNI enforce nahi karta. Enforcing CNI par yahan timeout aur exit ghair-zero aata, realistic format mein yehi farq hai.

## Audit note

Cover hai.
