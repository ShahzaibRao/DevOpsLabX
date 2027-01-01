# LimitRange, Default Values Aur Har Pod Ki Hadd

Pichle topic mein trap dekha tha: quota wale namespace mein Pod bina requests limits ke reject ho jata hai. Har developer se ye likhwana mushkil hai. LimitRange is ka hal hai. Ye namespace mein rehta hai aur har naye Pod par default requests aur limits khud laga deta hai, aur saath min aur max ki hadd bhi rakhta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: quota-demo
spec:
  limits:
  - type: Container
    default:
      cpu: 200m
      memory: 256Mi
      ephemeral-storage: 200Mi
    defaultRequest:
      cpu: 100m
      memory: 128Mi
      ephemeral-storage: 100Mi
    max:
      cpu: 500m
      memory: 512Mi
    min:
      cpu: 50m
      memory: 64Mi
```

## Step 2 — Dev Machine

```bash
kubectl apply -f limitrange.yaml
```

Output:

```
limitrange/default-limits created
```

LimitRange namespace mein laga.

## Step 3 — Dev Machine

```bash
kubectl run plain-pod --image=nginx:alpine -n quota-demo && kubectl describe pod plain-pod -n quota-demo | grep -A6 Limits
```

Output:

```
pod/plain-pod created
    Limits:
      cpu:                200m
      ephemeral-storage:  200Mi
      memory:             256Mi
    Requests:
      cpu:                100m
      ephemeral-storage:  100Mi
      memory:             128Mi
```

Bina resources likhe Pod bana, defaults LimitRange ne lagaye.

## Step 4 — Dev Machine

```bash
kubectl run big-pod --image=nginx:alpine -n quota-demo --limits=cpu=1
```

Output:

```
Error from server (Forbidden): pods "big-pod" is forbidden: maximum cpu usage per Container is 500m, but limit is 1
```

Max se zyada limit reject.

## Step 5 — Dev Machine

```bash
kubectl run small-pod --image=nginx:alpine -n quota-demo --requests=cpu=10m
```

Output:

```
Error from server (Forbidden): pods "small-pod" is forbidden: minimum cpu usage per Container is 50m, but request is 10m
```

Min se kam request bhi reject.

## CPU Aur Memory Units Ka Hisaab

LimitRange ki values parhne se pehle units saaf rakhein. CPU mein 1000m matlab 1 poora core, 500m matlab aadha core, 100m matlab core ka daswaan hissa. Sirf CPU par LimitRange lagayein to memory par is file se koi pabandi nahi lagti, aur CPU limit ka asar throttling hai: container marta nahi, sust ho jata hai. Host par saboot mein 50000/100000 dikhe to matlab 500m limit hai.

Memory mein Mi matlab 1024 wali ginati hai, 256Mi matlab 256 guna 1024 guna 1024 bytes. Sirf memory par LimitRange bhi lag sakta hai, default 256Mi, defaultRequest 128Mi, min 64Mi, max 512Mi jaisi had ke saath. CPU se farq yaad rakhein: memory limit cross ho to container OOMKilled hota hai, exit code 137 ke saath, throttling nahi hoti.


## Yaad rakhein

To LimitRange default bhi deta hai aur min max ki hadd bhi. Agle topic mein dekhenge ke ephemeral storage aur PVC par LimitRange kaise lagta hai, aur quota ka HPA ke saath kya taluq hai.
