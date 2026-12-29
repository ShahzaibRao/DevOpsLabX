# Ephemeral Storage, PVC LimitRange Aur Quota HPA Taluq

Pichle topic mein CPU aur memory ka LimitRange dekha. Lekin Pod sirf CPU memory nahi khata, disk bhi khata hai, logs aur cache se node ki disk bhar jati hai. Is liye LimitRange mein ephemeral-storage ki default aur hadd bhi rakhi jati hai. Lab mein default ephemeral limit 200Mi aur request 100Mi thi, aur plain Pod par ye khud lag gayi thi.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: storage-limits
  namespace: quota-demo
spec:
  limits:
  - type: PersistentVolumeClaim
    max:
      storage: 5Gi
    min:
      storage: 100Mi
```

## Step 2 — Dev Machine

```bash
kubectl apply -f storage-limitrange.yaml
```

Output:

```
limitrange/storage-limits created
```

PVC size ki hadd lagi.

## Step 3 — Dev Machine

```bash
kubectl describe limitrange default-limits -n quota-demo
```

Output:

```
Name:       default-limits
Namespace:  quota-demo
Type        Resource              Min  Max   Default Request  Default Limit
----        --------              ---  ---   ---------------  -------------
Container   cpu                   50m  500m  100m             200m
Container   ephemeral-storage     -    -     100Mi            200Mi
Container   memory                64Mi 512Mi 128Mi            256Mi
```

Ephemeral storage ki default bhi table mein nazar aati hai.

## Step 4 — Dev Machine

```bash
kubectl get events -n quota-demo --field-selector reason=FailedCreateReplicaSet
```

Output:

```
LAST SEEN   TYPE      REASON                    OBJECT                    MESSAGE
1m          Warning   FailedCreateReplicaSet    replicaset/web-abc        Error creating: pods "web-xyz" is forbidden: exceeded quota
```

HPA scaling quota par ruke to ye event milta hai. Ye output format ki misal hai, asal cluster par naam aur waqt mukhtalif honge.

## Yaad rakhein

To governance sirf CPU memory nahi, disk aur PVC bhi hai, aur HPA ki scaling quota se takra sakti hai. Agle topic mein namespace isolation ki baat karenge, ke namespace asal mein kitni deewar hai.
