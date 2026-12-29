# ResourceQuota, Namespace Mein Pod Ki Hadd

Ek team ka namespace hai, aur ek ghalat Deployment replicas 100 kar deta hai. Cluster ke saare nodes bhar jate hain, doosri team ke Pods Pending parh jate hain. Masla Pod ka nahi, hadd na hone ka hai. Is chapter mein hum Resource Governance samjhenge, aur pehla hathiyar ResourceQuota hai. Quota namespace par lagti hai, aur kehti hai is namespace mein itne se zyada nahi chalega.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: quota-demo
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: pod-quota
  namespace: quota-demo
spec:
  hard:
    pods: "2"
```

## Step 2 — Dev Machine

```bash
kubectl apply -f quota.yaml
```

Output:

```
namespace/quota-demo created
resourcequota/pod-quota created
```

Namespace aur Pod count quota bana.

## Step 3 — Dev Machine

```bash
kubectl run pod-1 --image=nginx:alpine -n quota-demo && kubectl run pod-2 --image=nginx:alpine -n quota-demo
```

Output:

```
pod/pod-1 created
pod/pod-2 created
```

2 Pods hadd ke andar ban gaye.

## Step 4 — Dev Machine

```bash
kubectl run pod-3 --image=nginx:alpine -n quota-demo
```

Output:

```
Error from server (Forbidden): pods "pod-3" is forbidden: exceeded quota: pod-quota, requested: pods=1, used: pods=2, limited: pods=2
```

Teesra Pod admission par ruk gaya, Pending nahi hua.

## Step 5 — Dev Machine

```bash
kubectl describe resourcequota pod-quota -n quota-demo
```

Output:

```
Name: pod-quota
Namespace: quota-demo
Resource  Used  Hard
--------  ----  ----
pods      2     2
```

Used aur Hard barabar, hadd poori.

## Yaad rakhein

To ResourceQuota namespace ki hadd hai, aur hadd cross ho to object banta hi nahi, Forbidden error aata hai. Agle topic mein dekhenge ke sirf Pod ginna kaafi nahi, CPU aur memory ki quota kaise lagti hai.
