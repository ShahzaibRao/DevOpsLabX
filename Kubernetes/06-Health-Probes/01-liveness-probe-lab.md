# Liveness Probe, Zinda Hai Ya Atak Gaya Hai

Pod Running nazar aana aur application ka asal mein jawab dena, ye 2 alag cheezein hain. Process zinda ho sakta hai lekin andar deadlock mein phansa ho, koi request ka jawab na de raha ho. Kubernetes ko ye farq kaise pata chale? Isi sawal ka jawab probe hai. Probe matlab kubelet waqt waqt par application se poochta hai, tum theek ho? Is chapter mein hum sehat ke yehi test samjhenge, aur pehla test liveness probe hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-pod
  labels:
    app: liveness
spec:
  containers:
  - name: web
    image: nginx:alpine
    ports:
    - containerPort: 80
    livenessProbe:
      httpGet:
        path: /healthz-missing
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f liveness.yaml
```

Output:

```
pod/liveness-pod created
```

Matlab: Probe jaan kar ghalat path par lagaya hai taake failure asal mein nazar aaye.

## Step 3 — Command (Dev Machine)

```bash
kubectl get pods -w
```

Output:

```
liveness-pod   1/1   Running   1 (12s ago)   40s
```

Matlab: RESTARTS barh raha hai, container bar bar restart ho raha hai.

## Step 4 — Command (Dev Machine)

```bash
kubectl describe pod liveness-pod
```

Output:

```
Warning  Unhealthy  kubelet  Liveness probe failed: HTTP probe failed with statuscode: 404
Normal   Killing    kubelet  Container web failed liveness probe, will be restarted
```

Matlab: Events saaf batate hain, pehle Unhealthy, phir Killing, wajah 404 hai.

## Recap

To yaad rakhein, liveness fail matlab container restart. Agle topic mein readiness probe dekhenge, jahan fail hone par restart nahi hota, kuch aur hota hai, aur in dono ko ghalat jagah lagana production ki mashhoor ghalti hai.
