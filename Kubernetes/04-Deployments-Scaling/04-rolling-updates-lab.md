# Rolling Updates, Bina Downtime Naya Version

Naya version bina downtime ke kaise aaye, is ka jawab rolling update hai. maxSurge aur maxUnavailable is khel ke 2 number hain, aur Recreate mein downtime pakka hai. Is lab mein dono strategies asal mein kar ke downtime ka saboot bhi lenge.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`web-deployment.yaml` file banayein:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:alpine
        ports:
        - containerPort: 80
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f web-deployment.yaml
kubectl set image deployment/web web=nginx:1.27-alpine
kubectl rollout status deployment/web
```

Output:

```
deployment.apps/web created
deployment.apps/web image updated
Waiting for deployment "web" rollout to finish: 1 of 3 updated replicas are available...
Waiting for deployment "web" rollout to finish: 2 of 3 updated replicas are available...
deployment "web" successfully rolled out
```

Matlab: Rolling update ek ek Pod badalta hai, har qadam par baaki Pods traffic sambhale hue hain, downtime nahi aaya.

## Step 3 — Command (Dev Machine)

```bash
kubectl get replicasets
```

Output:

```
NAME                 DESIRED   CURRENT   READY   AGE
web-67c964f674       0         0         0       5m
web-7d9f8c6b5        3         3         3       1m
```

Matlab: Purana ReplicaSet 0/0 par sambhal kar rakha hai, delete nahi hua. Yehi wapas jaane ka rasta hai.

## Step 4 — Command (Dev Machine)

```bash
kubectl patch deployment web -p '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'
kubectl set image deployment/web web=nginx:alpine
kubectl get pods
```

Output:

```
deployment.apps/web patched
deployment.apps/web image updated
No resources found in default namespace.
```

Matlab: Recreate mein saare purane Pod pehle marte hain, darmiyan mein ek bhi Pod nahi hota. Ye downtime ka saboot hai.

## Recap

Ek aur baat, maxUnavailable 0 ka matlab hai ke agar naya version kharab ho aur Pod tayyar hi na ho, to purane Pods chalte rahenge. Update atka rahega lekin website band nahi hogi. Ye hifazat agle topic mein asal mein kar ke dekhenge, kharab image de kar.

To aaj hum ne seekha, rolling update ek ek Pod badalta hai, maxSurge extra Pod ki ijazat hai, maxUnavailable kam hone ki ijazat hai, aur Recreate mein downtime pakka hai. Agle topic mein hum kharab update se wapas aana seekhenge, rollout history aur undo.
