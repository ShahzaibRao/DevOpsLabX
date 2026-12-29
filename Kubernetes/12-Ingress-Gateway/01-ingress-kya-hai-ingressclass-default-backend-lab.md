# Ingress Kya Hai, IngressClass Aur Default Backend

Is chapter mein hum cluster ke bahar se andar aane wale HTTP traffic ka darwaza samjhenge, Ingress aur Gateway API. Pehle masla dekhein. Service cluster ke andar Pods tak pohanchati hai, lekin bahar ke user ko har Service ke liye alag LoadBalancer ya NodePort dena mehenga aur be-tarteeb hai. Ek hi public IP aur ek hi domain par kai Services chalani hain, jaise example.local par web aur example.local/api par api. Ingress yehi routing rules likhne ka API object hai, host aur path dekh kar request sahi Service ko bhejna.

Lekin ek sach pehle din se saaf rakhein. Ingress khud traffic serve nahi karta. Ye sirf ek declaration hai jo etcd mein save hoti hai. Hamare cluster par hum ne Ingress banaya, host example.local, path / par web Service aur /api par api Service, saath TLS secret bhi joda. Object ban gaya, lekin kubectl get ingress mein ADDRESS wala column khaali raha. Kyun ke cluster mein koi Ingress controller maujood hi nahi tha, aur IngressClass bhi koi nahi thi. Rules likhe hue thay, un par amal karne wala koi nahi tha.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par asal capture hua wahan IngressClass koi nahi thi, Gateway API ki CRDs nahi theen, aur na Ingress controller tha na cert-manager. Ingress bana, host example.local, path / par web aur /api par api, TLS secret bhi bana, lekin ADDRESS khaali raha, controller ke baghair routing serve nahi hoti. Jahan install ke commands diye hain woh asal official tareeqe hain aur outputs un ka realistic format hain; apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Sirf dummy data istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example
spec:
  tls:
  - hosts:
    - example.local
    secretName: example-tls
  rules:
  - host: example.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
```

## Step 2 — Dev Machine

```bash
kubectl get ingressclass
```

Output:

```
No resources found
```

Cluster mein koi IngressClass nahi hai, yani koi controller register hi nahi hua. Ye asal capture hai.

## Step 3 — Dev Machine

```bash
kubectl apply -f ingress.yaml && kubectl get ingress
```

Output:

```
ingress.networking.k8s.io/example created
NAME      CLASS    HOSTS           ADDRESS   PORTS     AGE
example   <none>   example.local             80, 443   12s
```

Ingress ban gaya, host example.local, ports 80 aur 443, lekin ADDRESS khaali hai. Controller ke baghair routing serve nahi hoti. Ye asal capture hai.

## Step 4 — Dev Machine

```bash
kubectl describe ingress example
```

Output:

```
Name:             example
Namespace:        default
Address:
Ingress Class:    <none>
Default backend:  <default>
TLS:
  example-tls terminates example.local
Rules:
  Host           Path  Backends
  ----           ----  --------
  example.local
                 /      web:80 (10.42.1.20:80)
                 /api   api:80 (10.42.2.14:80)
Events:          <none>
```

Rules aur TLS secret theek likhe hain, backends ke endpoints bhi mil rahe hain, lekin Address khaali aur Events khaali hain. Declaration tayyar hai, amal karne wala controller ghayab hai.

## Break / Troubleshoot

IngressClass ka naam ghalat likh dein, masalan ingressClassName: nginx jab ke cluster mein woh class hai hi nahi. Ingress apply ho jaye ga, koi error nahi aaye ga, lekin ADDRESS hamesha khaali rahe ga. Fix ye hai ke pehle kubectl get ingressclass se asal class dekhein, phir wohi naam Ingress mein likhein ya class ko default mark karein.

## Cleanup

```bash
kubectl delete ingress example
```

## Yaad rakhein

To khulasa ye hai: Ingress routing rules ki declaration hai, IngressClass batati hai rules kis controller ke hain, default backend unmatched request sambhalta hai, aur controller ke baghair kuch serve nahi hota, hamare cluster par ADDRESS khaali rehna is ka saboot hai. Agle topic mein wohi ghayab cheez layenge, Ingress controller, aur dekhenge ke k3s mein Traefik pehle se kyun milta hai.
