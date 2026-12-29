# ClusterIP Service, Andar Ki Networking

ClusterIP cluster ke andar ka mustaqil pata hai. Pod IPs badalte rehte hain, Service IP nahi badalta. Asal capture mein selector mein typo `app=weeb` tha to endpoints khaali thay, theek kiya to teeno Pod IPs aa gaye. Selector hi Service aur Pod ko jorta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `7.4 Mastering_ClusterIP_Service.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [01-clusterip-endpoints-lab.md](../07-Services-DNS/01-clusterip-endpoints-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: web}
spec:
  replicas: 3
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      containers:
      - {name: web, image: nginx:alpine, ports: [{containerPort: 80}]}
---
apiVersion: v1
kind: Service
metadata: {name: web-svc}
spec:
  selector: {app: web}
  ports: [{port: 80, targetPort: 80}]
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f web.yaml && kubectl get svc web-svc
```

Output:

```
deployment.apps/web created
service/web-svc created
web-svc   ClusterIP   10.108.62.49   <none>   80/TCP
```

Matlab: ClusterIP mil gaya.

## Step 2 — Command (Dev Machine)

```bash
kubectl get endpoints web-svc
```

Output:

```
web-svc   10.244.0.22:80,10.244.1.63:80,10.244.2.50:80
```

Matlab: Teeno ready Pods endpoints mein hain. Selector ghalat ho to ye `<none>` ho jata hai, capture mein yehi hua tha.

## Step 3 — Command (Dev Machine)

```bash
curl -sI http://10.108.62.49
```

Output:

```
HTTP/1.1 200 OK
Server: nginx/1.31.11
```

Matlab: Dev Machine se ClusterIP par jawab aaya. Pod ke andar se `wget -qO- http://web-svc` naam se bhi chalta hai, DNS Service naam ko isi IP par le jata hai.

## Audit note

Cover hai.
