# Imperative Vs Declarative, Command Ya YAML

Deployment command se bhi banta hai aur YAML file se bhi. Command tez hai lekin setting kahin likhi nahi rehti, file git mein rehti hai aur har tabdeeli ka record banta hai. Is lab mein dono tareeqay kar ke farq saboot ke saath dekhenge.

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
kubectl create deployment web --image=nginx:alpine --replicas=3
kubectl get deployments
```

Output:

```
deployment.apps/web created
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    3/3     3            3           15s
```

Matlab: Imperative tareeqa: ek command se Deployment ban gaya, lekin setting kahin likhi nahi.

## Step 3 — Command (Dev Machine)

```bash
kubectl get deployment web -o yaml | head -30
```

Output:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: "2026-12-29T03:10:00Z"
  generation: 1
  name: web
  namespace: default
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
      - image: nginx:alpine
        name: web
```

Matlab: Command ke peeche bhi wohi YAML bani hai. Command sirf shortcut hai, andar cheez wohi hai.

## Step 4 — Command (Dev Machine)

```bash
kubectl delete deployment web
kubectl apply -f web-deployment.yaml
kubectl apply -f web-deployment.yaml
```

Output:

```
deployment.apps "web" deleted from default namespace
deployment.apps/web created
deployment.apps/web unchanged
```

Matlab: Declarative mein file dobara apply karne se Kubernetes khud hisaab lagata hai, kuch na badla ho to unchanged keh deta hai.

## Step 5 — Command (Dev Machine)

```bash
sed -i 's/replicas: 3/replicas: 5/' web-deployment.yaml
kubectl apply -f web-deployment.yaml
kubectl get deployments
```

Output:

```
deployment.apps/web configured
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    5/5     5            5           2m
```

Matlab: File badli, apply kiya, copies 5 ho gayin. Tabdeeli ka record file aur git mein rehta hai.

## Recap

To usool ye hai. Seekhne aur exam ke liye imperative tez hai, lekin production ke liye declarative, kyun ke file hi sach hai. Jo file mein hai wohi cluster mein hona chahiye, aur file git mein hai to har tabdeeli ka record hai.

Agle topic mein hum dekhenge ke production-ready Deployment ki YAML asal mein kaisi dikhti hai, sirf image aur replicas se kaam kyun nahi chalta.
