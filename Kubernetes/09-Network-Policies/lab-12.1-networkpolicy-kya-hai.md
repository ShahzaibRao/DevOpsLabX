# NetworkPolicy Kya Hai, Pod Ka Firewall

Default mein har Pod har Pod se baat kar sakta hai. NetworkPolicy ye darwaza band karti hai: jis Pod ko select karo, us ke liye sirf wohi traffic aayega jo policy ijazat de. Asal sach pehle: is cluster ka CNI Flannel tha jo NetworkPolicy enforce nahi karta. Policy ban gayi, describe mein isolated nazar aaya, lekin traffic chalta raha. Enforced behavior Calico ya Cilium par hota hai, wo hissa realistic format mein saaf label ke saath hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `12.1 Kubernetes_NetworkPolicy.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [01-networkpolicy-kya-hai-default-allow-lab.md](../11-NetworkPolicy/01-networkpolicy-kya-hai-default-allow-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: backend-deny-all}
spec:
  podSelector: {matchLabels: {app: backend}}
  policyTypes: [Ingress]
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f deny-all.yaml && kubectl describe netpol backend-deny-all
```

Output:

```
networkpolicy.networking.k8s.io/backend-deny-all created
Name:         backend-deny-all
PodSelector:  app=backend
Policy Types: Ingress
Ingress:    <none> (Selected pods are isolated for ingress connectivity)
```

Matlab: Policy keh rahi hai backend isolated hai.

## Step 2 — Command (Dev Machine)

```bash
kubectl exec client -- wget -qO- --timeout=3 http://backend-svc
```

Output:

```
<!DOCTYPE html><html><head><title>Welcome to nginx!</title>
```

Matlab: Lekin traffic phir bhi gaya, kyun ke Flannel enforce nahi karta. Calico/Cilium par yahan timeout aata, ye realistic farq hai jo hamesha yaad rakhna hai.

## Audit note

Cover hai, Flannel sach har jagah saaf hai.
