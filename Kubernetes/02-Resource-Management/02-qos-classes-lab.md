# QoS Classes, Guaranteed Burstable aur BestEffort

QoS ka matlab hai Quality of Service. Kubernetes har Pod ko resources ki bunyaad par teen darjon mein se ek darja deta hai: Guaranteed, Burstable ya BestEffort. Ye darja hum khud nahi likhte, Kubernetes requests aur limits dekh kar khud tay karta hai. Node par dabao aaye to kubelet isi darje se faisla karta hai ke kis Pod ko pehle nikala jaye aur kis ko aakhir tak bachaya jaye.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par maujood hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur PID mukhtalif honge.

## Step 1 — Teen Pods ki YAML file (Dev Machine)

`qos-pods.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: guaranteed-pod
spec:
  containers:
  - name: web
    image: nginx:alpine
    resources:
      requests: {cpu: "100m", memory: "128Mi"}
      limits: {cpu: "100m", memory: "128Mi"}
---
apiVersion: v1
kind: Pod
metadata:
  name: burstable-pod
spec:
  containers:
  - name: web
    image: nginx:alpine
    resources:
      requests: {cpu: "50m", memory: "64Mi"}
      limits: {cpu: "500m", memory: "256Mi"}
---
apiVersion: v1
kind: Pod
metadata:
  name: besteffort-pod
spec:
  containers:
  - name: web
    image: nginx:alpine
```

- `guaranteed-pod`: request aur limit barabar, CPU bhi aur memory bhi. Sab se ooncha darja, dabao mein sab se aakhir mein nikala jata hai.
- `burstable-pod`: aam halat mein thoda chahiye, zaroorat pare to zyada tak ja sakta hai, burst kar sakta hai. Darmiyana darja.
- `besteffort-pod`: na request, na limit. Jo bacha khucha mile wo is ka, aur dabao aaya to sab se pehle ye nikle ga.

## Step 2 — Pods banayein (Dev Machine)

```bash
kubectl apply -f qos-pods.yaml
```

Output:

```
pod/guaranteed-pod created
pod/burstable-pod created
pod/besteffort-pod created
```

## Step 3 — Har Pod ka darja poochhein (Dev Machine)

```bash
kubectl get pod guaranteed-pod -o jsonpath='{.status.qosClass}'
kubectl get pod burstable-pod -o jsonpath='{.status.qosClass}'
kubectl get pod besteffort-pod -o jsonpath='{.status.qosClass}'
```

Output:

```
Guaranteed
Burstable
BestEffort
```

Yehi baat `kubectl describe pod guaranteed-pod` mein `QoS Class: Guaranteed` ki line mein bhi nazar aati hai.

## Step 4 — Host par darje ki jagah dekhein (Worker Node)

```bash
sudo crictl ps
cat /proc/<pid>/cgroup
```

Matlab: Guaranteed Pod ka cgroup seedha `kubepods.slice` ke neeche hota hai, Burstable Pod `kubepods-burstable.slice` ke neeche jata hai. Darja sirf kagaz par nahi hai, host par Pod ki jagah hi us ke darje se tay hoti hai.

## Aam ghalti

Log memory ki request aur limit barabar kar dete hain lekin CPU par kuch nahi likhte, aur samajhte hain Pod Guaranteed ho gaya. Nahi hota. Guaranteed ke liye har container ki CPU aur memory dono ki request aur limit barabar honi chahiye. Ek bhi cheez kam ya zyada hui to darja gir kar Burstable ho jata hai, aur kuch bhi na diya ho to BestEffort.
