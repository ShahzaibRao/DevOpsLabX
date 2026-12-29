# Namespace Isolation, Deewar Kitni Pakki Hai

Is chapter mein hum ne quota aur LimitRange se namespace ko hadd di. Ab sawal ye hai ke namespace asal mein isolation deta kitna hai. Sach ye hai ke namespace sirf naam aur governance ki hadd hai, security ki deewar nahi. Ek namespace ka Pod doosre namespace ke Pod ko network par seedha call kar sakta hai, jab tak NetworkPolicy na lagi ho.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-a
  labels:
    pod-security.kubernetes.io/enforce: baseline
---
apiVersion: v1
kind: Namespace
metadata:
  name: team-b
  labels:
    pod-security.kubernetes.io/enforce: baseline
```

## Step 2 — Dev Machine

```bash
kubectl apply -f namespaces.yaml && kubectl get namespaces
```

Output:

```
namespace/team-a created
namespace/team-b created
NAME              STATUS   AGE
default           Active   1h
kube-system       Active   1h
quota-demo        Active   30m
team-a            Active   5s
team-b            Active   5s
```

Har team ka apna namespace.

## Step 3 — Dev Machine

```bash
kubectl get resourcequota,limitrange -n quota-demo
```

Output:

```
NAME                                AGE   REQUEST                                    LIMIT
resourcequota/pod-quota             30m   pods: 2/2
resourcequota/compute-quota         28m   requests.cpu: 0/500m, requests.memory: 0/512Mi
NAME                                 CREATED AT
limitrange/default-limits            25m
limitrange/storage-limits            20m
```

Governance ki dono cheezein ek nazar mein.

## Yaad rakhein

To governance ka chapter mukammal hua: quota kul hadd, LimitRange har Pod ki hadd, aur namespace isolation ki asal haisiyat. Agle chapter mein storage ki duniya khulegi, jahan data Pod ke marne ke baad bhi zinda rehta hai.
