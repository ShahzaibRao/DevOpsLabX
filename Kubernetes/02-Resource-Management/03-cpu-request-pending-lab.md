# CPU Request Zyada, Pod Pending Mein Kyun Atka Hai

Pending ka matlab hai Pod ban gaya hai lekin abhi tak kisi node par gaya nahi, scheduler us ke liye node nahi chun saka. Is lab mein wajah resources hain: request itni zyada ke koi node de hi na sake. Ye troubleshooting ki sab se aam shakal hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par maujood hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur PID mukhtalif honge.

## Step 1 — Zyada CPU mangne wale Pod ki YAML (Dev Machine)

`too-big.yaml` file banayein. Dhyaan dein, CPU request `100` hai, `100m` nahi, matlab 100 poore CPU:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: too-big
spec:
  containers:
  - name: web
    image: nginx:alpine
    resources:
      requests:
        cpu: "100"
        memory: "128Mi"
```

## Step 2 — Pod banayein aur halat dekhein (Dev Machine)

```bash
kubectl apply -f too-big.yaml
kubectl get pods
```

Output:

```
pod/too-big created
NAME      READY   STATUS    RESTARTS   AGE
too-big   0/1     Pending   0          10s
```

## Step 3 — Wajah Events mein dekhein (Dev Machine)

```bash
kubectl describe pod too-big
```

Output ka ahem hissa:

```
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  12s   default-scheduler  0/3 nodes available: 3 Insufficient cpu. preemption: 0/3 nodes are available: 3 No preemption victims found for incoming pod.
```

Matlab: scheduler ne teeno nodes dekhe, kisi ke paas 100 CPU ki jagah nahi. `Insufficient cpu` saaf bata raha hai ke masla request ka hai. Preemption se bhi kaam nahi bana, kyun ke doosre Pods nikaal kar bhi 100 CPU nahi banta.

## Step 4 — Request theek kar ke dobara chalain (Dev Machine)

YAML mein CPU request `100` ki jagah `100m` karein aur dobara apply karein:

```bash
kubectl apply -f too-big.yaml
kubectl get pods
```

Output:

```
pod/too-big configured
NAME      READY   STATUS    RESTARTS   AGE
too-big   1/1     Running   0          20s
```

## Yaad rakhein

Scheduler hamesha requests ka hisaab lagata hai, limits ka nahi. Pod Pending mein atka ho to sab se pehle `kubectl describe pod` ke Events parhein, wajah wahin likhi hoti hai.
