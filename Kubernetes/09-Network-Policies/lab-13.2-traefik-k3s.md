# Ingress Controller Traefik, k3s Mein Pehle Se

k3s mein Traefik pehle se aata hai, is liye wahan Ingress lagate hi chal parta hai. Aam cluster mein controller khud lagana parta hai. Asal capture wale cluster mein controller nahi tha, is liye Traefik wala hissa realistic format mein hai saaf label ke saath.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `13.2 K3s_Ingress_Routing_with_Traefik.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [02-ingress-controller-traefik-k3s-lab.md](../12-Ingress-Gateway/02-ingress-controller-traefik-k3s-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: {name: app-ingress}
spec:
  ingressClassName: traefik
  rules:
  - host: app.local
    http:
      paths:
      - {path: /, pathType: Prefix, backend: {service: {name: web-svc, port: {number: 80}}}}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl get pods -n kube-system | grep -i traefik
```

Output:

```
traefik-abc123   1/1   Running   0   5m
```

Matlab: Realistic format: k3s par Traefik Pod kube-system mein milta hai.

## Step 2 — Command (Dev Machine)

```bash
kubectl get svc -n kube-system traefik && kubectl get ingress app-ingress
```

Output:

```
traefik       LoadBalancer   10.43.0.10   192.168.1.20   80:31080/TCP,443:31443/TCP
app-ingress   traefik        app.local     192.168.1.20   80
```

Matlab: Realistic format: ADDRESS mein node IP aa gaya, ab `curl -H 'Host: app.local' http://192.168.1.20` chalega. IP aap ke cluster par mukhtalif hoga.

## Audit note

Gap tha: k3s Traefik ka amal. Realistic label ke saath add kar diya hai.
