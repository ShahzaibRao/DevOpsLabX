# PriorityClass Aur Preemption, Ahem Pod Ka Dhakka

Ab tak hum ne dekha Pod kahan jayega. Ab sawal hai, agar jagah hi na ho to kya hoga? Aam tor par Pod Pending mein intezaar karta hai. Lekin agar Pod bohat ahem ho, masalan production ki asal application, aur node par kam ahem Pods ne jagah gheri ho, to Kubernetes kam ahem Pod ko nikaal kar ahem Pod ko jagah de sakta hai. Isay preemption kehte hain, aur ahem hone ka darja PriorityClass se milta hai.

PriorityClass ek number hai. Zyada number matlab zyada ahem. Aam Pod ki priority 0 hoti hai. Aap apni ahem application ko 1000 de sakte hain aur test wale kaam ko -100. Jab jagah ki ladai ho, to zyada priority wala jeet-ta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Worker nodes par labels lage hain: `node-01` par `disktype=ssd` aur `zone=a`, `node-02` par `disktype=hdd` aur `zone=b`. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`priority.yaml` file banayein:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high
value: 1000
globalDefault: false
description: "Ahem application ke liye"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low
value: -100
globalDefault: false
description: "Kam ahem kaam ke liye"
```

## Step 1b — low/high Pods (Dev Machine)

```yaml
# low-1, low-2, low-3: priorityClassName: low, resources.requests.cpu: 400m
# high-pod: priorityClassName: high, resources.requests.cpu: 400m
apiVersion: v1
kind: Pod
metadata:
  name: high-pod
spec:
  priorityClassName: high
  containers:
  - name: web
    image: nginx:alpine
    resources:
      requests: {cpu: "400m"}
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f priority.yaml
kubectl get priorityclasses
```

Output:

```
priorityclass.scheduling.k8s.io/high created
priorityclass.scheduling.k8s.io/low created
NAME                      VALUE        GLOBAL-DEFAULT   AGE
high                      1000         false            5s
low                       -100         false            5s
system-cluster-critical   2000000000   false            1h
system-node-critical      2000000000   false            1h
```

Matlab: high ki value 1000 hai, low ki -100. System Pods ki priority 2000000000 hai, sab se zyada.

## Step 3 — Command (Dev Machine)

```bash
kubectl get pods -o wide
```

Output:

```
NAME       READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
high-pod   1/1     Running   0          20s   10.244.1.21   node-01   <none>           <none>
low-1      1/1     Running   0          2m    10.244.1.22   node-01   <none>           <none>
low-3      1/1     Running   0          2m    10.244.2.18   node-02   <none>           <none>
```

Matlab: high-pod Running hai. low-2 ghayab hai, usay preempt kar ke jagah banayi gayi thi.

## Step 4 — Command (Dev Machine)

```bash
kubectl describe pod high-pod
```

Output:

```
Priority:             1000
Priority Class Name:  high
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  20s   default-scheduler  Successfully assigned default/high-pod to node-01
```

Matlab: Describe mein Priority 1000 saaf nazar aa raha hai.

## Yaad rakhein

To aaj hum ne seekha, PriorityClass Pod ka darja hai, jagah na ho to zyada priority wala Pod kam priority wale ko preempt kar ke jagah le leta hai, aur saboot Events mein Preempted line hai. Agle topic mein PodDisruptionBudget dekhenge, jo is ke ulta hai, ye kehta hai ke meri copies ko ek had se zyada ek saath mat nikaalo.
