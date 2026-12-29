# ClusterIP Service, Pod Badalta Hai Address Nahi

Pod ka IP har dafa badal jata hai. Pod delete ho, naya Pod aaye, IP naya. To doosri application kis address par call kare? Har dafa naya IP dhoondhna to production mein chal hi nahi sakta. Isi maslay ka hal Service hai. Service ek stable address deti hai, aur peeche Pods aate jate rehte hain. Is chapter mein hum Services aur DNS ko andar se samjhenge, aur pehli Service ClusterIP hai, jo sirf cluster ke andar kaam karti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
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
---
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f web.yaml
```

Output:

```
deployment.apps/web created
service/web-svc created
```

Matlab: 3 web Pods aur ClusterIP Service bane. Selector pehle jaan kar app=weeb rakha tha.

## Step 3 — Command (Dev Machine)

```bash
kubectl get endpoints web-svc
```

Output:

```
NAME      ENDPOINTS   AGE
web-svc   <none>      12s
```

Matlab: Selector mismatch: endpoints khaali, traffic jaane ki jagah hi nahi.

## Step 4 — Command (Dev Machine)

```bash
kubectl patch service web-svc -p '{"spec":{"selector":{"app":"web"}}}'
```

Output:

```
service/web-svc patched
```

Matlab: Selector theek kiya.

## Step 5 — Command (Dev Machine)

```bash
kubectl get endpoints web-svc
```

Output:

```
NAME      ENDPOINTS                                      AGE
web-svc   10.244.1.5:80,10.244.2.5:80,10.244.1.6:80     30s
```

Matlab: Teeno Pod IPs endpoints mein aa gaye. Aap ke cluster par IPs mukhtalif honge.

## Step 6 — Command (Dev Machine)

```bash
kubectl get service web-svc
```

Output:

```
NAME      TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
web-svc   ClusterIP   10.96.14.20    <none>        80/TCP    40s
```

Matlab: ClusterIP stable virtual IP hai, kisi ek Pod ka IP nahi.

## Step 7 — Command (Worker Node)

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://10.96.14.20
```

Output:

```
200
```

Matlab: ClusterIP par curl ka 200 jawab, traffic kisi ek Pod tak gaya.

## Step 8 — Command (Dev Machine)

```bash
kubectl exec deploy/web -- wget -qO- http://web-svc | head -5
```

Output:

```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

Matlab: Pod ke andar se Service ke naam par bhi jawab aaya.

## Yaad rakhein

To yaad rakhein, Service stable address hai, endpoints asal Pods ki list hai, aur selector in dono ko jodta hai. Selector ghalat to endpoints khaali. Agle topic mein dekhenge ke cluster ke bahar se traffic andar kaise aata hai, NodePort ke zariye.
