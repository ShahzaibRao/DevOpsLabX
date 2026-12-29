# Canary Aur Blue-Green, Naya Version Thora Thora Kar Ke

Naya version pehle thore users ko, phir sab ko. Canary aur blue-green Kubernetes mein alag cheez nahi, wohi Deployment, label aur Service selector se bante hain. Is lab mein 90/10 traffic taqseem curl se gin kar sabit karenge aur blue-green switch ek command mein karenge.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`canary.yaml` file banayein:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: shop
      version: stable
  template:
    metadata:
      labels:
        app: shop
        version: stable
        shop: "true"
    spec:
      containers:
      - name: web
        image: nginx:alpine
        ports:
        - containerPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: shop
      version: canary
  template:
    metadata:
      labels:
        app: shop
        version: canary
        shop: "true"
    spec:
      containers:
      - name: web
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector:
    shop: "true"
  ports:
  - port: 80
    targetPort: 80
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f canary.yaml
kubectl get endpoints shop
```

Output:

```
deployment.apps/shop-stable created
deployment.apps/shop-canary created
service/shop created
NAME   ENDPOINTS                                                                                                    AGE
shop   10.244.1.21:80,10.244.1.22:80,10.244.1.23:80,10.244.2.21:80,10.244.2.22:80 + 5 more...                     20s
```

Matlab: Service ke peeche 10 endpoints hain, 9 stable aur 1 canary. Selector sirf mushtarka label shop=true par hai.

## Step 3 — Command (Dev Machine)

```bash
for i in $(seq 1 20); do curl -sI http://shop | grep -i server; done | sort | uniq -c
```

Output:

```
     19 Server: nginx/1.31.11
      1 Server: nginx/1.27.5
```

Matlab: 20 jawabon mein 19 purane version ke, 1 naye ka. Takreeban 90/10 taqseem ka saboot hai.

## Step 4 — Command (Dev Machine)

```bash
kubectl patch service shop -p '{"spec":{"selector":{"app":"shop","version":"green"}}}'
curl -sI http://shop | grep -i server
```

Output:

```
service/shop patched
Server: nginx/1.27.5
```

Matlab: Blue-green switch: selector badla aur wahi Service ab naye version ka jawab de rahi hai, ek lamhay mein saara traffic badal gaya.

## Recap

Lab mein blue-green kar ke dekhte hain. Pehle curl par purana Server version aata hai. Service ka selector patch kar ke green karte hain. Wahi Service, wahi address, ab jawab mein naya version hai. Switch ek command mein ho gaya.

To aaj hum ne seekha, canary aur blue-green koi jaadu nahi, wohi Deployment, label aur Service selector ka khel hai. Agle topic mein hum Deployment aur Service ke is rishte ko gehraai se dekhenge, ke Service asal mein Pods ko dhoondhti kaise hai.
