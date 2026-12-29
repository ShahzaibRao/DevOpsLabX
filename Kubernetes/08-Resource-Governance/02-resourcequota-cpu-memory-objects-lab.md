# CPU Memory Aur Object Quota, Scopes Ke Saath

Pichle topic mein hum ne Pod ginne ki quota dekhi. Lekin 2 Pods bhi poora node kha sakte hain agar un ki requests bari hon. Is liye quota CPU aur memory par bhi lagti hai. requests.cpu aur requests.memory namespace ki kul maang ki hadd hai, limits.cpu aur limits.memory kul ceiling ki hadd.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: quota-demo
spec:
  hard:
    pods: "2"
    services: "1"
    secrets: "1"
    requests.cpu: "500m"
    requests.memory: 512Mi
    limits.cpu: "1"
    limits.memory: 1Gi
```

## Step 2 — Dev Machine

```bash
kubectl apply -f compute-quota.yaml
```

Output:

```
resourcequota/compute-quota created
```

CPU, memory aur object quota lagi.

## Step 3 — Dev Machine

```bash
kubectl create service clusterip svc-1 --tcp=80:80 -n quota-demo && kubectl create service clusterip svc-2 --tcp=80:80 -n quota-demo
```

Output:

```
service/svc-1 created
Error from server (Forbidden): services "svc-2" is forbidden: exceeded quota: compute-quota, requested: services=1, used: services=1, limited: services=1
```

Doosri Service quota par ruk gayi.

## Step 4 — Dev Machine

```bash
kubectl create secret generic dummy-1 --from-literal=password=dummy -n quota-demo && kubectl create secret generic dummy-2 --from-literal=password=dummy -n quota-demo
```

Output:

```
secret/dummy-1 created
Error from server (Forbidden): secrets "dummy-2" is forbidden: exceeded quota: compute-quota, requested: secrets=1, used: secrets=1, limited: secrets=1
```

Doosra Secret bhi ruk gaya. Sirf dummy value istemal karein.

## Step 5 — Dev Machine

```bash
kubectl describe resourcequota compute-quota -n quota-demo
```

Output:

```
Resource         Used   Hard
--------         ----   ----
limits.cpu       0      1
limits.memory    0      1Gi
pods             2      2
requests.cpu     0      500m
requests.memory  0      512Mi
secrets          1      1
services         1      1
```

Har resource ka Used aur Hard ek screen par.

## Yaad rakhein

To quota teen satahon par hai: Pod count, CPU memory, aur object counts, scopes se chhant kar. Agle topic mein LimitRange dekhenge jo har Pod ki apni hadd aur default tay karta hai.
