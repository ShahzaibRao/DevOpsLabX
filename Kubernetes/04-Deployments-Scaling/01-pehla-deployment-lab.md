# Pehla Deployment, Pod Ko Sambhalne Wala Controller

Production mein Pod gir jaye to naya Pod khud banna chahiye, koi uth kar nahi banayega. Deployment yehi kaam karta hai, lekin khud Pod nahi banata: Deployment ReplicaSet banata hai aur ReplicaSet Pods banata hai. Is lab mein pehla Deployment bana kar owner chain, self-healing aur scale teeno ka saboot lenge.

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
kubectl apply -f web-deployment.yaml
kubectl get deployments
kubectl get replicasets
kubectl get pods
```

Output:

```
deployment.apps/web created
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    3/3     3            3           20s
NAME                 DESIRED   CURRENT   READY   AGE
web-67c964f674       3         3         3       20s
NAME                       READY   STATUS    RESTARTS   AGE
web-67c964f674-8x2kq       1/1     Running   0          20s
web-67c964f674-m4tzp       1/1     Running   0          20s
web-67c964f674-q7vbn       1/1     Running   0          20s
```

Matlab: Deployment ne ReplicaSet web-67c964f674 banaya, ReplicaSet ne 3 Pods banaye. Teeno Pod naamon mein wohi hash hai, ye pod-template-hash hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl describe pod web-67c964f674-8x2kq | grep -i controlled
kubectl describe replicaset web-67c964f674 | grep -i controlled
```

Output:

```
Controlled By:  ReplicaSet/web-67c964f674
Controlled By:  Deployment/web
```

Matlab: Owner chain ka saboot: Pod ka malik ReplicaSet, ReplicaSet ka malik Deployment.

## Step 4 — Command (Dev Machine)

```bash
kubectl delete pod web-67c964f674-8x2kq
kubectl get pods
```

Output:

```
pod "web-67c964f674-8x2kq" deleted from default namespace
NAME                       READY   STATUS    RESTARTS   AGE
web-67c964f674-m4tzp       1/1     Running   0          2m
web-67c964f674-q7vbn       1/1     Running   0          2m
web-67c964f674-z3rwd       1/1     Running   0          5s
```

Matlab: Self-healing: Pod delete hua to ReplicaSet ne foran naya Pod bana diya, gintee phir 3 ho gayi.

## Step 5 — Command (Dev Machine)

```bash
kubectl run akela-pod --image=nginx:alpine
kubectl delete pod akela-pod
kubectl get pod akela-pod
```

Output:

```
pod/akela-pod created
pod "akela-pod" deleted from default namespace
Error from server (NotFound): pods "akela-pod" not found
```

Matlab: Bina controller wala Pod delete ho to wapas nahi aata. Yehi Deployment ka asal faida hai.

## Step 6 — Command (Dev Machine)

```bash
kubectl scale deployment web --replicas=5
kubectl get pods
kubectl scale deployment web --replicas=2
```

Output:

```
deployment.apps/web scaled
NAME                       READY   STATUS    RESTARTS   AGE
web-67c964f674-m4tzp       1/1     Running   0          3m
web-67c964f674-q7vbn       1/1     Running   0          3m
web-67c964f674-z3rwd       1/1     Running   0          1m
web-67c964f674-b8nxc       1/1     Running   0          8s
web-67c964f674-h5kpf       1/1     Running   0          8s
deployment.apps/web scaled
```

Matlab: Scale karna sirf ek number badalna hai, copies banana ya kam karna controller ka kaam hai.

## Recap

Copies barhani hon to kubectl scale deployment web --replicas=5 chalate hain, 5 Pods ban jate hain. Kam karni hon to replicas 2 kar dein, 2 reh jate hain. Ek number badla, baaki kaam controller ka hai.

To aaj hum ne seekha, Deployment khud Pod nahi banata, ReplicaSet banata hai aur ReplicaSet Pods banata hai, owner chain har jagah likhi hoti hai, Pod gir jaye to naya khud ban jata hai, aur scale karna sirf ek number hai. Agle topic mein hum dekhenge ke Deployment banane ke 2 tareeqay hain, command se ya YAML se, aur production mein kaun sa sahi hai.
