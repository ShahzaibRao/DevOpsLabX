# Readiness vs Liveness, Restart Ya Traffic Band

Pichle topic mein liveness fail hua to container restart ho gaya. Lekin har masla restart se hal nahi hota. Application abhi shuru ho rahi hai, cache garam ho raha hai, ya kuch dair ke liye wo traffic lene ke qabil nahi. Aisi halat mein restart karna ghalat hoga, sahi kaam ye hai ke traffic rok do, application ko waqt do. Ye readiness probe ka kaam hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-pod
  labels:
    app: readiness
spec:
  containers:
  - name: web
    image: nginx:alpine
    ports:
    - containerPort: 80
    readinessProbe:
      exec:
        command: ["test", "-f", "/tmp/ready"]
      periodSeconds: 5
    livenessProbe:
      tcpSocket:
        port: 80
      periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: readiness-svc
spec:
  selector:
    app: readiness
  ports:
  - port: 80
    targetPort: 80
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f readiness.yaml && kubectl get pods
```

Output:

```
pod/readiness-pod created
service/readiness-svc created
readiness-pod   0/1   Running   0   30s
```

Matlab: Pod Running hai lekin 0/1, ready nahi, restart 0 hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl get endpoints readiness-svc
```

Output:

```
NAME            ENDPOINTS   AGE
readiness-svc   <none>      30s
```

Matlab: Endpoints khaali hain, traffic kahin nahi jayega. EndpointSlice mein ready false hai.

## Step 4 — Command (Dev Machine)

```bash
kubectl exec readiness-pod -- touch /tmp/ready && kubectl get pods && kubectl get endpoints readiness-svc
```

Output:

```
readiness-pod   1/1   Running   0   1m
readiness-svc   10.244.x.x:80   1m
```

Matlab: File bante hi probe kamyab, Pod 1/1, endpoint wapas aa gaya. IP aap ke cluster par mukhtalif hoga.

## Extra Break — iptables DROP Aur Process Kill (Realistic Format)

Ye hissa format ki misal hai, asal capture file-test se hua tha, is liye output ka dawa nahi, sirf tareeqa hai. Farq asal mein dekhna ho to do alag tor karein.

Pehla tor, traffic roko, process zinda rakho. Command (Worker Node, jis node par Pod hai):

```bash
sudo iptables -I INPUT -p tcp --dport 80 -j DROP
```

Phir Dev Machine se check karein:

```bash
kubectl get pods && kubectl get endpoints readiness-svc
```

Matlab: Readiness fail hogi, endpoint khaali ho jayega, lekin RESTARTS nahi barhega, kyun ke process zinda hai, sirf jawab nahi de raha. Kaam ho jaye to Worker Node par rule wapas hata dein:

```bash
sudo iptables -D INPUT -p tcp --dport 80 -j DROP
```

Doosra tor, process hi maar do. Command (Dev Machine):

```bash
kubectl exec readiness-pod -- kill 1
```

Matlab: Ab liveness bhi fail hogi aur kubelet container restart karega, RESTARTS barh jayega. Yehi asal farq hai: readiness traffic band karti hai, liveness container dobara chalati hai.


## Recap

Agle topic mein startupProbe hai, jo in dono ki ek purani uljhan hal karta hai, wo application jo shuru hone mein hi bohat waqt leti hai.
