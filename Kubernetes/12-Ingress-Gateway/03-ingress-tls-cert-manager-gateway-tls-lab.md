# Ingress TLS, cert-manager Aur Gateway API TLS

Pichle topic mein controller darwaza ban gaya, ab us darwaze par taala lagate hain. TLS ka matlab hai browser aur controller ke darmiyan encrypted connection, taake password aur data raste mein koi na parh sake. Ingress mein tls section likhte hain, hosts ki list aur secretName. Woh secret type kubernetes.io/tls ka hota hai, jis mein tls.crt aur tls.key hote hain. Controller ye secret parh kar us host ke liye wohi certificate pesh karta hai. Hamare cluster par aisa secret bana tha, lekin controller na hone se certificate serve nahi hua.

Asal masla certificate ki zindagi hai. Certificate expire ho jaye to browser laal warning deta hai aur user bhaag jata hai. Haath se certificate banana, secret mein daalna aur har kuch mahine renew karna bhoolne wala kaam hai. cert-manager yehi kaam automatic karta hai. Ye ek controller hai jo Certificate aur Issuer resources dekhta hai, ACME protocol se Let's Encrypt jaisi authority se certificate mangta hai, secret mein rakhta hai, aur expire hone se pehle khud renew kar deta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par asal capture hua wahan IngressClass koi nahi thi, Gateway API ki CRDs nahi theen, aur na Ingress controller tha na cert-manager. Ingress bana, host example.local, path / par web aur /api par api, TLS secret bhi bana, lekin ADDRESS khaali raha, controller ke baghair routing serve nahi hoti. Jahan install ke commands diye hain woh asal official tareeqe hain aur outputs un ka realistic format hain; apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Sirf dummy data istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
    - http01:
        ingress:
          class: nginx
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - example.com
    secretName: example-tls
  rules:
  - host: example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

## Step 2 — Dev Machine

```bash
kubectl create secret tls example-tls --cert=cert.pem --key=key.pem
```

Output:

```
secret/example-tls created
```

Haath se bana TLS secret. Hamare capture mein bhi aisa hi secret bana tha, lekin controller na hone se serve nahi hua.

## Step 3 — Dev Machine

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.16.2/cert-manager.yaml
```

Output:

```
namespace/cert-manager created
customresourcedefinition.apiextensions.k8s.io/certificates.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/clusterissuers.cert-manager.io created
deployment.apps/cert-manager created
deployment.apps/cert-manager-webhook created
deployment.apps/cert-manager-cainjector created
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. cert-manager apni CRDs aur teen Deployments ke saath aata hai.

## Step 4 — Dev Machine

```bash
kubectl apply -f clusterissuer.yaml && kubectl apply -f ingress.yaml && kubectl get certificate
```

Output:

```
clusterissuer.cert-manager.io/letsencrypt-prod created
ingress.networking.k8s.io/example created
NAME          READY   SECRET        AGE
example-tls   True    example-tls   45s
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Annotation dekh kar cert-manager ne Certificate banaya, challenge hal kiya aur secret bhar diya. READY True matlab certificate mil gaya.

## Step 5 — Dev Machine

```bash
kubectl describe certificate example-tls | grep -A3 "Status:"
```

Output:

```
Status:
  Conditions:
    Type:    Ready
    Status:  True
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Renewal bhi cert-manager khud kare ga, expire se pehle naya certificate secret mein aa jaye ga.

## Break / Troubleshoot

Certificate READY False rahe to kubectl describe certificate aur kubectl get challenge dekhein. Aam wajah ye hoti hai ke domain ka DNS controller ke IP par nahi ja raha, ya HTTP-01 challenge wala path kisi aur rule mein phans gaya. Pehle bahar se curl kar ke dekhein ke domain asal mein controller tak pohanchta hai ya nahi.

## Cleanup

```bash
kubectl delete ingress example
kubectl delete clusterissuer letsencrypt-prod
kubectl delete secret example-tls
```

## Yaad rakhein

To khulasa ye hai: Ingress TLS secret se certificate milta hai, cert-manager us secret ko automatic banata aur renew karta hai, aur Gateway API mein TLS listener par lagta hai Terminate ya Passthrough mode ke saath. Agle topic mein routing ki tafseel dekhenge, path-based aur host-based rules, aur rewrite ka woh nuqta jahan aksar log phanste hain.
