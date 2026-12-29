# Ingress, Cluster Ka Front Door

Ingress ek hi darwaze se host aur path ke hisaab se traffic alag services ko bhejta hai. Lekin Ingress sirf rule hai, usay chalane wala controller chahiye. Asal capture mein Ingress ban gaya, ADDRESS khaali raha kyun ke controller tha hi nahi.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `13.1 Ingress__Cluster_Front_Door.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [01-ingress-kya-hai-ingressclass-default-backend-lab.md](../12-Ingress-Gateway/01-ingress-kya-hai-ingressclass-default-backend-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: {name: example-ingress}
spec:
  rules:
  - host: example.local
    http:
      paths:
      - {path: /, pathType: Prefix, backend: {service: {name: web-svc, port: {number: 80}}}}
      - {path: /api, pathType: Prefix, backend: {service: {name: api-svc, port: {number: 80}}}}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl get ingressclass
```

Output:

```
No resources found
```

Matlab: Controller hi nahi hai.

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f ingress.yaml && kubectl get ingress example-ingress
```

Output:

```
ingress.networking.k8s.io/example-ingress created
NAME              CLASS    HOSTS           ADDRESS   PORTS
 example-ingress   <none>   example.local             80, 443
```

Matlab: ADDRESS khaali hai. Rule ban gaya, serve karne wala koi nahi. Controller lagte hi yehi Ingress chal parega.

## Audit note

Cover hai.
