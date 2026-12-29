# Path-Based Routing, Ek Host Kai Apps

Ek host par `/` web ko, `/api` api ko. PathType Prefix matlab is se shuru honay wala har path. Rewrite annotation controller ke hisaab se badalta hai, is liye path routing mein rewrite ka khayal rakhna parta hai warna backend ko poora path milta hai jo wo samajhta nahi.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `13.4 Ingress_Path-Based_Routing.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [04-path-host-routing-rewrite-lab.md](../12-Ingress-Gateway/04-path-host-routing-rewrite-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: {name: path-routing}
spec:
  rules:
  - host: example.local
    http:
      paths:
      - {path: /api, pathType: Prefix, backend: {service: {name: api-svc, port: {number: 80}}}}
      - {path: /, pathType: Prefix, backend: {service: {name: web-svc, port: {number: 80}}}}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f path-routing.yaml && kubectl describe ingress path-routing
```

Output:

```
ingress.networking.k8s.io/path-routing created
Rules:
  Host           Path  Backends
  example.local  /api  api-svc:80
                 /     web-svc:80
```

Matlab: Rules saaf nazar aa rahe hain. Controller ho to dono path alag jawab denge, realistic format mein yehi hota hai.

## Audit note

Cover hai.
