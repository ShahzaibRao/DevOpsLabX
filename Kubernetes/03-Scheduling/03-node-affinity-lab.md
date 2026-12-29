# Node Affinity, Required Aur Preferred Shartein

Pichle topic mein nodeSelector dekha, jo sirf barabar wali shart hai. Ab node affinity dekhte hain, jo usi ka taqatwar roop hai. Affinity ka matlab hai khinchav, Pod kis node ki taraf khinchta hai. Is mein do qisam ki shartein hain. Required matlab sakht shart, poori na ho to Pod schedule hi nahi hoga. Preferred matlab naram pasand, poori ho jaye to behtar, na ho to bhi Pod chal jayega.

Production mein ye farq bohat kaam ka hai. Database ke liye SSD sakht shart ho sakti hai, wahan HDD par chalana manzoor nahi. Lekin kisi aam web Pod ke liye zone b pasand ho sakti hai, lekin agar wahan jagah na ho to doosra zone bhi chalega. Required majboori hai, preferred pasand hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Worker nodes par labels lage hain: `node-01` par `disktype=ssd` aur `zone=a`, `node-02` par `disktype=hdd` aur `zone=b`. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`affinity-pod.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: affinity-pod
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
  containers:
  - name: web
    image: nginx:alpine
```

## Step 1b — preferred-pod.yaml / notin-pod.yaml (Dev Machine)

```yaml
# preferred-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: preferred-pod
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
          - key: zone
            operator: In
            values: [b]
  containers:
  - name: web
    image: nginx:alpine
---
# notin-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: notin-pod
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: NotIn
            values: [hdd]
  containers:
  - name: web
    image: nginx:alpine
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f affinity-pod.yaml
kubectl get pods -o wide
```

Output:

```
pod/affinity-pod created
NAME           READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
affinity-pod   1/1     Running   0          9s    10.244.1.14   node-01   <none>           <none>
```

Matlab: Required shart `disktype In ssd` sirf node-01 par poori hui.

## Step 3 — Command (Dev Machine)

```bash
kubectl apply -f preferred-pod.yaml
kubectl get pods -o wide
```

Output:

```
pod/preferred-pod created
NAME            READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
preferred-pod   1/1     Running   0          8s    10.244.2.14   node-02   <none>           <none>
```

Matlab: Preferred shart `zone In b` weight 100 ke saath node-02 par poori hui. Jagah na hoti to Pod doosre node par bhi ja sakta tha.

## Step 4 — Command (Dev Machine)

```bash
kubectl apply -f notin-pod.yaml
kubectl get pods -o wide
```

Output:

```
pod/notin-pod created
NAME         READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
notin-pod    1/1     Running   0          7s    10.244.1.15   node-01   <none>           <none>
```

Matlab: `disktype NotIn hdd` wali shart node-01 par poori hui, node-02 bahar ho gaya.

## Yaad rakhein

Ab tor kar dekhte hain. Required shart mein aisi value likh dein jo kisi node par hai hi nahi, to Pod Pending rahe ga aur FailedScheduling event aayega, bilkul nodeSelector wale nvme Pod ki tarah. Lekin preferred mein ghalat pasand likh dein to Pod phir bhi schedule ho jayega, sirf pasand poori nahi hogi. Isi liye sakht shart sirf wahin lagayein jahan waqai majboori ho, warna Pod atka rahe ga.

To aaj hum ne seekha, node affinity mein required sakht hai, preferred naram hai weight ke saath, operators In, NotIn aur Exists hain, aur terms ke darmiyan OR logic hai. Agle topic mein hum node ki bajaye Pod ki taraf dekhenge, pod affinity aur anti-affinity, jahan Pod doosre Pod ke saath ya us se door rehna chahta hai.
