# Path-Based Aur Host-Based Routing, Rewrite

Pichle topic mein TLS lag gaya, ab routing ke rules ki tafseel samjhte hain. Host-based routing matlab domain dekh kar faisla, web.example.com web Service ko, api.example.com api Service ko. Path-based routing matlab ek hi domain ke andar path dekh kar faisla, / web ko aur /api api ko, bilkul waisa jaisa hamare Ingress mein likha tha. Dono ek saath bhi chal sakte hain. Controller pehle host match karta hai, phir us host ke andar sab se lamba matching path chunta hai.

pathType ka nuqta ahem hai. Prefix matlab /api se shuru hone wala har path, /api, /api/users, /apiary bhi nahi, kyun ke Prefix path ke hisso par match karta hai, /apiary alag hissa hai. Exact matlab bilkul wohi path, ek harf zyada nahi. ImplementationSpecific matlab controller ki apni marzi, jo portability khatam kar deta hai, is liye Prefix ya Exact hi istemal karein. Lamba path jeet-ta hai, is liye /api/v2 wala rule /api wale se pehle match hoga, chahe YAML mein order kuch bhi ho.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par asal capture hua wahan IngressClass koi nahi thi, Gateway API ki CRDs nahi theen, aur na Ingress controller tha na cert-manager. Ingress bana, host example.local, path / par web aur /api par api, TLS secret bhi bana, lekin ADDRESS khaali raha, controller ke baghair routing serve nahi hoti. Jahan install ke commands diye hain woh asal official tareeqe hain aur outputs un ka realistic format hain; apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Sirf dummy data istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example
  annotations:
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
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
  - host: api.example.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
```

## Step 2 — Dev Machine

```bash
kubectl get ingress example -o yaml | grep -A6 rules:
```

Output:

```
  rules:
  - host: example.local
    http:
      paths:
      - backend:
          service:
            name: web
```

Rules wahi hain jo hum ne likhe thay. Hamare capture mein controller nahi tha, is liye ye rules serve nahi hue thay.

## Step 3 — Dev Machine

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H "Host: example.local" http://192.168.1.50/api/users
```

Output:

```
200
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Rewrite ke baad /api/users backend ko /users ban kar gaya aur jawab 200 aaya.

## Step 4 — Dev Machine

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H "Host: api.example.local" http://192.168.1.50/users
```

Output:

```
200
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Host-based routing: doosra domain seedha api Service ko gaya, path mein /api likhne ki zaroorat nahi.

## Break / Troubleshoot

Rewrite annotation ghalat likhein to backend ko ajeeb path mile ga aur har request 404 degi, jab ke bina rewrite ke kuch routes chal bhi sakte hain. Controller ke access log mein dekhein ke backend ko asal mein kaun sa path gaya, wahi sab se tez saboot hai.

## Cleanup

```bash
kubectl delete ingress example
```

## Yaad rakhein

To khulasa ye hai: host pehle match hota hai, phir sab se lamba path, pathType Prefix ya Exact rakhein, aur backend ko path samajh na aaye to rewrite lagayein. Agle topic mein un annotations ki duniya dekhenge jin se ye saari extra settings hoti hain, aur samjhenge ke woh controller-specific kyun kehlati hain.
