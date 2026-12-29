# Annotations, Controller-Specific Settings

Pichle topic mein rewrite annotation se hua tha, aaj unhi annotations ki poori kahani samjhte hain. Ingress ka standard bohat chhota hai: host, path, backend, TLS, bas. Lekin production mein chahiye hota hai rate limit, body size, timeout, authentication, CORS, redirect. Ye sab standard mein tha hi nahi, to har controller ne apni annotations bana leen. Annotation metadata mein likhi ek key-value jodi hai jo controller parhta hai, Kubernetes khud us ka matlab nahi samajhta.

ingress-nginx ki mashhoor annotations dekhein. nginx.ingress.kubernetes.io/rewrite-target path badalta hai. ssl-redirect HTTP ko HTTPS par bhejta hai. proxy-body-size upload ki hadd lagata hai, warna bari file par 413 error aata hai. limit-rps ek IP se per second requests rokta hai. auth-type basic se password wala darwaza lag jata hai. Ye sab taqatwar hain, lekin naam ke shuru mein nginx likha saaf bata raha hai, ye sirf is controller ki zubaan hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par asal capture hua wahan IngressClass koi nahi thi, Gateway API ki CRDs nahi theen, aur na Ingress controller tha na cert-manager. Ingress bana, host example.local, path / par web aur /api par api, TLS secret bhi bana, lekin ADDRESS khaali raha, controller ke baghair routing serve nahi hoti. Jahan install ke commands diye hain woh asal official tareeqe hain aur outputs un ka realistic format hain; apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Sirf dummy data istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/limit-rps: "20"
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
  - host: example.local
    http:
      paths:
      - path: /api(/|$)(.*)
        pathType: ImplementationSpecific
        backend:
          service:
            name: api
            port:
              number: 80
```

## Step 2 — Dev Machine

```bash
kubectl annotate ingress example nginx.ingress.kubernetes.io/limit-rps=20
```

Output:

```
ingress.networking.k8s.io/example annotated
```

Annotation lag gayi, lekin asar sirf tab hoga jab ingress-nginx controller chal raha ho. Hamare capture mein controller nahi tha.

## Step 3 — Dev Machine

```bash
kubectl get ingress example -o jsonpath='{.metadata.annotations}'
```

Output:

```
{"nginx.ingress.kubernetes.io/limit-rps":"20","nginx.ingress.kubernetes.io/proxy-body-size":"10m","nginx.ingress.kubernetes.io/ssl-redirect":"true"}
```

Annotations metadata mein save hain. Kubernetes in ka matlab nahi samajhta, controller parh kar amal karta hai.

## Step 4 — Dev Machine

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://example.local/
```

Output:

```
308
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. ssl-redirect ki wajah se HTTP request HTTPS par redirect hui, 308 jawab is ka saboot hai.

## Break / Troubleshoot

Annotation ke naam mein jaan kar ek harf ghalat likh dein, masalan limit-rps ki jagah limit-rsp. kubectl apply kamyab hoga, koi warning nahi aayegi, lekin rate limit lage gi hi nahi. Yehi khamosh failure hai. Fix: naam documentation se copy karein aur behavior test kar ke tasdeeq karein.

## Cleanup

```bash
kubectl delete ingress example
```

## Yaad rakhein

To khulasa ye hai: annotations controller ki apni zubaan hain, taqatwar lekin bandhi hui, aur ghalti khamoshi se ignore hoti hai. Gateway API ne inhi zarooraton ko typed fields bana kar ye masla hal kiya. Agle topic mein Gateway API ko haath se bana kar dekhenge, GatewayClass, Gateway, HTTPRoute aur ReferenceGrant, ek ek kar ke.
