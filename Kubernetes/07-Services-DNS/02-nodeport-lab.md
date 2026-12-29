# NodePort, Har Node Par Ek Darwaza

Pichle topic mein Service sirf cluster ke andar thi. Ab sawal hai, bahar wala user andar kaise aaye? Sab se seedha tareeqa NodePort hai. NodePort har node par ek port khol deta hai, 30000 se 32767 ke darmiyan. Us port par jo bhi aaye, wo Service ke Pods tak pohonch jata hai, chahe Pod us node par ho ya kisi doosre node par.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30614
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f nodeport.yaml
```

Output:

```
service/web-nodeport created
```

Matlab: NodePort Service bani.

## Step 3 — Command (Dev Machine)

```bash
kubectl get service web-nodeport
```

Output:

```
NAME           TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
web-nodeport   NodePort   10.96.22.31    <none>        80:30614/TCP   9s
```

Matlab: 80 Service port hai, 30614 har node par khula port hai.

## Step 4 — Command (Dev Machine)

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://<node-1-ip>:30614
```

Output:

```
200
```

Matlab: Pehle worker node ke IP par jawab aaya.

## Step 5 — Command (Dev Machine)

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://<node-2-ip>:30614
```

Output:

```
200
```

Matlab: Doosre worker node par bhi wohi jawab, darwaza har node par hai.

## Yaad rakhein

To NodePort matlab har node par khula darwaza, ek hi port, peeche wohi Service aur wohi endpoints. Agle topic mein LoadBalancer, ExternalName aur headless Service dekhenge, teeno ka kaam bilkul alag hai.
