# StatefulSet, Naam Aur Pehchan Wala Pod

Database ke members ek jaise nahi hote, har ek ka naam, address aur data apna hota hai. StatefulSet Pod ko mustaqil pehchan deta hai jo delete hone par bhi wapas milti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`web-statefulset.yaml` file banayein:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None
  selector:
    app: web
  ports:
  - port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: web-headless
  replicas: 3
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
kubectl apply -f web-statefulset.yaml
kubectl get pods -l app=web
```

Output:

```
service/web-headless created
statefulset.apps/web created
NAME    READY   STATUS    RESTARTS   AGE
web-0   1/1     Running   0          40s
web-1   1/1     Running   0          25s
web-2   1/1     Running   0          10s
```

Matlab: Naam tartib se hain web-0, web-1, web-2 aur umar se saaf hai ke bane bhi tartib se hain, pehle web-0 ready hua phir agla bana.

## Step 3 — Command (Dev Machine)

```bash
kubectl get service web-headless
```

Output:

```
NAME           TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
web-headless   ClusterIP   None         <none>        80/TCP    40s
```

Matlab: CLUSTER-IP None hai, yehi headless ki pehchan hai, koi darmiyani address nahi.

## Step 4 — Command (Dev Machine)

```bash
kubectl exec web-2 -- nslookup web-0.web-headless
```

Output:

```
Name:      web-0.web-headless.default.svc.cluster.local
Address:   <web-0-pod-ip>
```

Matlab: Naam se seedha web-0 ka Pod IP mila. IP aap ke cluster par mukhtalif hoga.

## Step 5 — Command (Dev Machine)

```bash
kubectl delete pod web-1
kubectl get pods -l app=web -o wide
```

Output:

```
pod "web-1" deleted from default namespace
NAME    READY   STATUS    RESTARTS   AGE   IP            NODE
web-0   1/1     Running   0          3m    <pod-ip>      <node>
web-1   1/1     Running   0          15s   <naya-pod-ip> <node>
web-2   1/1     Running   0          2m    <pod-ip>      <node>
```

Matlab: web-1 wahi naam se wapas aaya, IP naya hai lekin pehchan wahi hai.

## Recap

Ab asal imtehan. web-1 delete karte hain. Naya Pod web-1 naam se hi wapas aata hai, naam wahi, pehchan wahi, sirf IP naya hai. Deployment mein ye mumkin nahi tha. Agle topic mein dekhenge ke is pehchan ke saath disk kaise bandhti hai, volumeClaimTemplates se har Pod ki apni PVC.
