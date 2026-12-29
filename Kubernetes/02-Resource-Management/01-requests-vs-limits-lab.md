# Requests vs Limits, Pod Kitna Mangta Hai Kitna Le Sakta Hai

Pod node ke resources kitne istemal kare ga, ye faisla requests aur limits karte hain. Request ka matlab hai Pod ko kam se kam itna chahiye; scheduler node chunte waqt requests ka hisaab lagata hai. Limit ka matlab hai Pod is se zyada nahi le sakta; limit chalte hue Pod par asal mein laagu hoti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par maujood hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur PID mukhtalif honge.

## Step 1 — Pod ki YAML file (Dev Machine)

`res-pod.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: res-pod
spec:
  containers:
  - name: web
    image: nginx:alpine
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"
```

- CPU request `100m` matlab 1 CPU ka daswan hissa, kyun ke `1000m` barabar 1 CPU hota hai.
- Scheduler is Pod ke liye `100m` CPU aur `128Mi` memory ki jagah pakki samjhe ga, lekin chalte hue Pod `500m` CPU aur `256Mi` memory tak ja sakta hai, us se aage nahi.

## Step 2 — Pod banayein (Dev Machine)

```bash
kubectl apply -f res-pod.yaml
kubectl get pods -o wide
```

Output:

```
pod/res-pod created
NAME      READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
res-pod   1/1     Running   0          15s   10.244.2.10   node-02   <none>           <none>
```

## Step 3 — Describe mein requests aur limits dekhein (Dev Machine)

```bash
kubectl describe pod res-pod
```

Output ka ahem hissa:

```
Containers:
  web:
    Image:          nginx:alpine
    Limits:
      cpu:     500m
      memory:  256Mi
    Requests:
      cpu:        100m
      memory:     128Mi
QoS Class:                   Burstable
```

Matlab: Kubernetes ne wohi values note ki hain jo YAML mein likhi theen. `QoS Class: Burstable` wali line agle lab ki kahani hai.

## Step 4 — Node par allocated resources dekhein (Dev Machine)

```bash
kubectl describe node node-02
```

Output ka ahem hissa:

```
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests    Limits
  --------           --------    ------
  cpu                450m (45%)  1050m (105%)
  memory             416Mi (22%) 832Mi (44%)
```

Matlab: CPU limits ka jod node ki CPU se zyada hai, 105 percent. Isay overcommit kehte hain: sab ko ek saath poora hissa nahi mil sakta, lekin aam halat mein sab ek saath maangte bhi nahi. Requests ka hisaab sakht hai, wo node ki had se aage nahi ja sakta.

## Step 5 — Asal istemal dekhein (Dev Machine)

```bash
kubectl top pod res-pod
```

Output:

```
NAME      CPU(cores)   MEMORY(bytes)
res-pod   1m           8Mi
```

Matlab: `kubectl top` metrics-server se data leta hai. Agar metrics-server na ho ya us ki API tayyar na ho to error aata hai ke Metrics API available nahi hai; us surat mein pehle metrics-server check karein, Pod ko qasoorwaar na thehrayein.

## Step 6 — Host par cgroup ka saboot (Worker Node)

Limit asal deewar hai aur ye deewar Linux kernel ka cgroup banata hai. Worker node par ja kar Pod ka cgroup dhoondhein:

```bash
sudo crictl ps
sudo crictl inspect <container-id> | grep -i -m2 '"pid"'
cat /proc/<pid>/cgroup
```

`cgroup` path mein `kubepods-burstable.slice` nazar aaye ga. Us cgroup folder mein ja kar:

```bash
cat cpu.max
cat memory.max
cat cpu.weight
```

Output:

```
50000 100000
268435456
17
```

Matlab: `cpu.max` mein `50000 100000` ka matlab hai har 100000 microseconds mein container 50000 microseconds CPU le sakta hai, matlab aadha CPU, bilkul hamari `500m` limit. `memory.max` mein `268435456` bytes matlab `256Mi`, bilkul hamari memory limit. Aur `cpu.weight` mein `17` hamari `100m` request se bana hai: jab CPU ke liye ladai ho to hissa weight tay karta hai. To request ladai ke waqt hissa tay karti hai, limit deewar banati hai. Cgroup files bina sudo parhi ja sakti hain, sudo sirf `crictl` ke liye chahiye.

## Yaad rakhein

CPU compressible resource hai: limit se zyada maango to kernel slow kar deta hai, maarta nahi. Memory incompressible hai: limit se aage jao to kernel maar deta hai. Dono asar aane wale labs mein asal mein kar ke dekhenge.
