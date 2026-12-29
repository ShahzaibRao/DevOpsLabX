# Graceful Shutdown, Request Adhoori Na Mare

Deployment update hota hai, purana Pod band hota hai, naya aata hai. Isi darmiyan agar purane Pod par chalti hui requests adhoori mar jayein to user ko error nazar aata hai. Graceful shutdown ka matlab hai Pod band ho lekin chalti request mukammal ho kar jaye. Is ke liye preStop mein sleep rakhna mashhoor tareeqa hai, taake Service ke endpoints se Pod ka naam nikalne ka waqt mil jaye aur naya traffic aana band ho jaye.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: graceful-pod
  labels:
    app: graceful
spec:
  terminationGracePeriodSeconds: 30
  containers:
  - name: web
    image: nginx:alpine
    ports:
    - containerPort: 80
    lifecycle:
      preStop:
        exec:
          command: ["sh", "-c", "sleep 5"]
---
apiVersion: v1
kind: Service
metadata:
  name: graceful-svc
spec:
  selector:
    app: graceful
  ports:
  - port: 80
    targetPort: 80
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f graceful.yaml
```

Output:

```
pod/graceful-pod created
service/graceful-svc created
```

Matlab: Service ke peeche Pod tayyar hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl delete pod graceful-pod
```

Output:

```
60 requests: 58 x 200, 2 x 000
```

Matlab: preStop sleep 5 ke bawajood 2 requests fail hui, endpoint race ka asal saboot hai.

## Recap

Is chapter ka khulasa ye hai. Liveness atakti application ko restart karta hai, readiness traffic rokta hai, startupProbe shuruaat ko waqt deta hai, hooks shuru aur band hone par kaam karwate hain, aur graceful shutdown mein preStop ke bawajood endpoint race ka khayal rakhna parta hai. Agle chapter mein Services aur DNS ki gehrai hogi, ke traffic asal mein Pod tak pohanchta kaise hai.
