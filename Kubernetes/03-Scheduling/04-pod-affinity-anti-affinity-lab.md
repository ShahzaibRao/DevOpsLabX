# Pod Affinity Aur Anti-Affinity, Saath Ya Door

Ab tak hum Pod ko node se jod rahe thay. Ab Pod ko Pod se jodte hain. Pod affinity ka matlab hai, ye Pod us Pod ke saath ek hi node par rehna chahta hai. Pod anti-affinity ka matlab hai, ye Pod us Pod se door, alag node par rehna chahta hai.

Production mein dono ki wajah saaf hai. Agar aap ki application apne cache ke saath ek hi node par ho, to network ka safar chhota hota hai aur jawab tez milta hai, ye affinity hai. Aur agar aap ki application ki 3 copies ek hi node par aa jayein aur wo node band ho jaye, to teeno ek saath gir jayengi. Is liye copies ko alag alag nodes par phailana anti-affinity hai. Ek tez raftar ke liye hai, doosra hifazat ke liye.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Worker nodes par labels lage hain: `node-01` par `disktype=ssd` aur `zone=a`, `node-02` par `disktype=hdd` aur `zone=b`. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`pod-affinity.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
  labels:
    app: web
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: cache
        topologyKey: kubernetes.io/hostname
  containers:
  - name: web
    image: nginx:alpine
```

## Step 2 — Command (Dev Machine)

```bash
kubectl run cache-pod --image=redis:alpine --labels=app=cache
kubectl apply -f pod-affinity.yaml
kubectl get pods -o wide
```

Output:

```
pod/cache-pod created
pod/app-pod created
NAME        READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
app-pod     1/1     Running   0          11s   10.244.1.16   node-01   <none>           <none>
cache-pod   1/1     Running   0          20s   10.244.1.17   node-01   <none>           <none>
```

Matlab: app-pod aur cache-pod ek hi node par hain. Pod affinity ne app ko cache ke saath rakha.

## Step 3 — Command (Dev Machine)

```bash
kubectl apply -f anti-affinity.yaml
kubectl get pods -o wide -l app=web
```

Output:

```
deployment.apps/web created
NAME                  READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
web-7d9f8c6b5-abc12   1/1     Running   0          15s   10.244.1.18   node-01   <none>           <none>
web-7d9f8c6b5-def34   1/1     Running   0          15s   10.244.2.15   node-02   <none>           <none>
```

Matlab: Anti-affinity ki wajah se dono replicas alag alag worker nodes par hain.

## Yaad rakhein

Ek ahem baat, pod affinity scheduler ka kaam mushkil bana deti hai, kyun ke har naye Pod ke liye usay baaki Pods ko bhi dekhna parta hai. Bare cluster mein zyada affinity rules scheduling ko slow kar sakte hain. Is liye ye wahin lagayein jahan waqai faida ho.

To aaj hum ne seekha, pod affinity Pods ko saath rakhti hai tez raftar ke liye, anti-affinity alag nodes par phailati hai hifazat ke liye, topologyKey daira tay karta hai, aur required sakht hai jab ke preferred naram. Agle topic mein topologySpreadConstraints dekhenge, jo copies ko barabar phailane ka aur saaf tareeqa hai.
