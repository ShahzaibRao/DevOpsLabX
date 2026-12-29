# VolumeSnapshot, Expansion Aur PVC Clone

Data hai to backup bhi chahiye. VolumeSnapshot PVC ki ek tasveer hai, ek point in time ki copy, jis se naya PVC restore ho sakta hai. Pehle VolumeSnapshotClass banti hai jo batati hai snapshot kis driver se bane ga, phir VolumeSnapshot object PVC ki taraf ishara karta hai. Snapshot Ready ho jaye to usi se naya PVC bana kar data wapas mil jata hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: csi-snapclass
driver: ebs.csi.aws.com
deletionPolicy: Delete
---
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: data-snapshot
spec:
  volumeSnapshotClassName: csi-snapclass
  source:
    persistentVolumeClaimName: data-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc-restored
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 5Gi
  dataSource:
    name: data-snapshot
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
```

## Step 2 — Dev Machine

```bash
kubectl apply -f snapshot.yaml && kubectl get volumesnapshot
```

Output:

```
volumesnapshotclass.snapshot.storage.k8s.io/csi-snapclass created
volumesnapshot.snapshot.storage.k8s.io/data-snapshot created
NAME            READYTOUSE   SOURCEPVC   SOURCESNAPSHOTCONTENT   RESTORESIZE   SNAPSHOTCLASS   AGE
data-snapshot   true         data-pvc                            5Gi           csi-snapclass   1m
```

Format ki misal hai. Lab mein snapshot controller nahi tha, apne cluster par asal output dekhein.

## Step 3 — Dev Machine

```bash
kubectl patch pvc data-pvc -p '{"spec":{"resources":{"requests":{"storage":"10Gi"}}}}' && kubectl get pvc data-pvc
```

Output:

```
persistentvolumeclaim/data-pvc patched
NAME       STATUS   VOLUME    CAPACITY   ACCESS MODES   STORAGECLASS
 data-pvc   Bound    pvc-1234  10Gi       RWO            fast-ssd
```

Expansion ke baad capacity 10Gi. Format ki misal hai, allowVolumeExpansion lazmi hai.

## Yaad rakhein

To snapshot data ki tasveer hai, expansion size barhana hai, clone seedhi copy hai. Agle topic mein projected volume, fsGroup aur subPath ke trap dekhenge.
