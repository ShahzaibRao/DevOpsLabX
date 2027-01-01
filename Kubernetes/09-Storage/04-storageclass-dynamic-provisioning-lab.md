# StorageClass, Storage Khud Ban Jaye

Pichle topic mein PV haath se banaya tha. Production mein har PVC ke liye admin PV banata phire, ye nahi chalta. StorageClass is ka hal hai. Ye ek template hai jo batata hai storage kis provisioner se bane gi, kis type ki ho gi. PVC mein storageClassName likh dein, PV khud ban kar bind ho jata hai, isay dynamic provisioning kehte hain.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 5Gi
```

## Step 2 — Dev Machine

```bash
kubectl get storageclass
```

Output:

```
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION
fast-ssd (default)   ebs.csi.aws.com         Delete          WaitForFirstConsumer   true
```

Ye output format ki misal hai. Hamare lab mein dynamic provisioner nahi tha, apne cloud cluster par asal output dekhein.

## Step 3 — Dev Machine

```bash
kubectl apply -f pvc.yaml && kubectl get pvc,pv
```

Output:

```
persistentvolumeclaim/data-pvc created
NAME                             STATUS   VOLUME                                     CAPACITY
persistentvolumeclaim/data-pvc   Bound    pvc-1234abcd-5678-90ef-ghij-klmnopqrstuv   5Gi
```

PVC bante hi PV khud bana aur bind ho gaya. Format ki misal hai, asal naam aap ke cluster par mukhtalif hoga.

## NFS Dynamic Provisioner Ka Workflow (Realistic Format)

Dynamic provisioning ka ek aam setup NFS provisioner hai: StorageClass provisioner ko batati hai, PVC aate hi provisioner NFS par directory bana kar PV khud bana deta hai. Is lab cluster mein koi StorageClass nahi thi, asal capture mein `kubectl get storageclass` par No resources found aaya tha, is liye ye workflow realistic format mein hai. Apne provisioner ka asal naam lagayein.

YAML file (Dev Machine):

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: {name: nfs-dynamic}
provisioner: example.com/nfs-provisioner   # apne provisioner ka naam
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

Command (Dev Machine):

```bash
kubectl apply -f pvc-dynamic.yaml && kubectl get pvc,pv
```

Output (realistic format):

```
persistentvolumeclaim/data created
data   Bound   pvc-3f2a1b   1Gi   RWO   nfs-dynamic
```

Matlab: Provisioner ne PV khud banaya aur PVC Bound ho gaya. WaitForFirstConsumer ho to PV tab banta hai jab Pod schedule ho jaye, taake storage sahi jagah bane.


## Yaad rakhein

To StorageClass storage ka template hai, dynamic provisioning khudkar hai, WaitForFirstConsumer zone ka khayal rakhta hai. Agle topic mein ek mashhoor trap dekhenge, Deployment ke saath PVC lagana.
