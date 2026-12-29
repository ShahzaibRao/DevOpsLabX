# Init Containers: Tayyari Pehle, Application Baad Mein

Kabhi application shuru hone se pehle tayyari chahiye hoti hai: config file banana, database ka intezar karna, data download karna. Init containers yehi kaam karte hain. Ye tartib se ek ek kar ke chalte hain, har ek ko kamyabi se band hona parta hai (exit code 0), tab ja kar application container shuru hota hai. Ek init container fail ho jaye to application kabhi shuru nahi hoti.

Is lab mein hum init containers ki tartib, shared volume se file ka safar, aur failing init container ka asar dekhenge.

> **Setup:** Saari commands Dev Machine par chalengi. Koi package install nahi karna para. Outputs asal cluster par perform kar ke liye gaye hain.

## Step 1 — Do init containers aur ek app (Dev Machine)

`init-pod.yaml` banayein. Pehla init container shared volume mein file likhta hai, doosra use parhta hai, phir app use parhti hai:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-pod
  labels:
    app: init-pod
spec:
  initContainers:
  - name: first-init
    image: busybox:1.36
    command: ["sh", "-c", "echo first-init; echo hello-from-init > /data/msg.txt"]
    volumeMounts:
    - name: data
      mountPath: /data
  - name: second-init
    image: busybox:1.36
    command: ["sh", "-c", "echo second-init; cat /data/msg.txt"]
    volumeMounts:
    - name: data
      mountPath: /data
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "echo app-start; cat /data/msg.txt"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    emptyDir: {}
```

```bash
kubectl apply -f init-pod.yaml
kubectl get pods
```

Output:

```
pod/init-pod created
NAME       READY  STATUS     RESTARTS  AGE
init-pod   0/1    Completed  0         13s
```

Har container ke logs alag alag dekhein (Dev Machine):

```bash
kubectl logs init-pod -c first-init
kubectl logs init-pod -c second-init
kubectl logs init-pod -c app
```

Output:

```
first-init
second-init
hello-from-init
app-start
hello-from-init
```

Matlab: tartib bilkul waisi hui jaisi likhi thi. File pehle init ne likhi, doosre init aur app dono ne parhi, kyun ke teeno ek hi shared volume (`emptyDir`) dekh rahe thay.

## Step 2 — Describe mein init containers ka saboot (Dev Machine)

```bash
kubectl describe pod init-pod
```

Output ke `Init Containers` hisse mein har init container ke liye ye nazar aayega:

```
Init Containers:
  first-init:
    Image:         busybox:1.36
    State:         Terminated
      Reason:      Completed
      Exit Code:   0
```

Matlab: init container `Terminated` hai, `Reason: Completed`, `Exit Code: 0`. Yehi kamyabi ki shart hai jis ke baad agla container chala.

## Step 3 — Tor kar dekhein: failing init container (Dev Machine)

`init-fail.yaml` banayein. Init container fail hota hai, app nginx hai:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-fail
spec:
  restartPolicy: Never
  initContainers:
  - name: bad-init
    image: busybox:1.36
    command: ["sh", "-c", "echo init-failing; exit 1"]
  containers:
  - name: app
    image: nginx:alpine
```

```bash
kubectl apply -f init-fail.yaml
kubectl get pods
kubectl logs init-fail -c bad-init
```

Output:

```
pod/init-fail created
NAME        READY  STATUS      RESTARTS  AGE
init-fail   0/1    Init:Error  0         20s
init-failing
```

Matlab: STATUS `Init:Error` hai, READY `0/1`, aur app container kabhi shuru hi nahi hua. `restartPolicy: Never` hai is liye dobara koshish bhi nahi hui.

Ab wahi Pod `restartPolicy: Always` (default) ke saath banayein to kubelet init container ko baar baar restart karta hai, backoff barhta jata hai, aur STATUS `Init:CrashLoopBackOff` aur `Init:Error` ke darmiyan ghoomta rehta hai. App phir bhi shuru nahi hoti, jab tak init kamyab na ho.

## Cleanup (Dev Machine)

```bash
kubectl delete pod init-pod init-fail
```

## Recap

- Init containers tartib se chalte hain, har ek ka exit code 0 lazmi hai, phir app shuru hoti hai.
- Shared volume (`emptyDir`) se init container ki likhi file app tak pohanchti hai.
- Init fail ho to app kabhi shuru nahi hoti; STATUS mein `Init:Error` ya `Init:CrashLoopBackOff` nazar aata hai.
- Wajah hamesha init container ke logs mein milti hai: `kubectl logs <pod> -c <init-container>`.
