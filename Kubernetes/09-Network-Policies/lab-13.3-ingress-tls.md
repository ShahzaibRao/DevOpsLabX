# Ingress TLS, HTTPS Ka Taala

TLS secret Ingress ko do, controller HTTPS par wohi certificate pesh karta hai. Asal capture mein self-signed certificate se TLS secret bana aur Ingress mein lag gaya, lekin controller na honay se termination serve nahi hui. Production mein cert-manager asal certificate khud la kar renew karta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `13.3 Securing_Kubernetes_Ingress.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [03-ingress-tls-cert-manager-gateway-tls-lab.md](../12-Ingress-Gateway/03-ingress-tls-cert-manager-gateway-tls-lab.md)

## YAML (Dev Machine)

```yaml
# pehle certificate banao (Dev Machine)
# openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj '/CN=example.local'
```

## Step 1 — Command (Dev Machine)

```bash
kubectl create secret tls example-tls --cert=tls.crt --key=tls.key
```

Output:

```
secret/example-tls created
```

Matlab: TLS secret ban gaya, type kubernetes.io/tls.

## Step 2 — Command (Dev Machine)

```bash
kubectl describe ingress example-ingress | grep -A2 TLS
```

Output:

```
TLS:
  example-tls terminates example.local
```

Matlab: Ingress keh raha hai is host ka TLS is secret se khatam hoga. Controller ho to `curl -k https://example.local` chalega, realistic format mein yehi nateeja hai.

## Audit note

Cover hai.
