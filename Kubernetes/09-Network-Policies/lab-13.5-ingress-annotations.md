# Ingress Annotations, Controller Ki Khaas Taqat

Annotations controller-specific hoti hain: Traefik ki annotation nginx controller nahi samjhega. Purani file HTTP se HTTPS redirect aur basic-auth dikhati hai. Ye hissa realistic format mein hai kyun ke capture wale cluster mein controller nahi tha.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `13.5 Ingress__Power_of_Annotations.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [05-annotations-controller-specific-lab.md](../12-Ingress-Gateway/05-annotations-controller-specific-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: redirect-https
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
    traefik.ingress.kubernetes.io/router.tls: "true"
spec:
  ingressClassName: traefik
  rules:
  - host: example.local
    http:
      paths:
      - {path: /, pathType: Prefix, backend: {service: {name: web-svc, port: {number: 80}}}}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl create secret generic basic-auth --from-file=auth
```

Output:

```
secret/basic-auth created
```

Matlab: Realistic format: basic-auth ke liye htpasswd file se secret banta hai, phir annotation us ki taraf ishara karti hai.

## Step 2 — Command (Dev Machine)

```bash
curl -sI http://example.local
```

Output:

```
HTTP/1.1 308 Permanent Redirect
Location: https://example.local/
```

Matlab: Realistic format: redirect annotation ka nateeja. Controller badlo to annotation bhi badalni paregi, yehi is topic ki asal seekh hai.

## Audit note

Cover hai, annotations realistic label ke saath hain.

## Asal captured proof — annotations (2026-12-29)

[Dev Machine] Ingress par `rewrite-target` aur `ssl-redirect` annotations laga kar describe kiya, annotations nazar aayein, `Events: <none>` raha.

Matlab: Controller na ho to annotation sirf likhi rehti hai, koi us par amal nahi karta. Annotation controller ki zubaan hai.
