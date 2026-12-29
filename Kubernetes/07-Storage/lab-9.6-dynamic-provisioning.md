# Dynamic Provisioning, StorageClass Khud PV Banaye

Static PV haath se banta hai, dynamic mein StorageClass ka provisioner PVC dekh kar khud PV bana deta hai. Purani file NFS provisioner lagati hai. Is cluster mein koi StorageClass nahi thi, is liye ye hissa realistic format mein hai saaf label ke saath. Usool asal hai: PVC mein storageClassName do, PV khud banega, WaitForFirstConsumer ho to Pod schedule honay par banega.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `9.6 Dynamic_Kubernetes_Storage.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [04-storageclass-dynamic-provisioning-lab.md](../09-Storage/04-storageclass-dynamic-provisioning-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: {name: nfs-dynamic}
provisioner: example.com/nfs-provisioner   # apne provisioner ka naam
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

## Step 1 — Command (Dev Machine)

```bash
kubectl get storageclass
```

Output:

```
No resources found
```

Matlab: Ye asal capture hai: is cluster mein StorageClass thi hi nahi, is liye manual PV banana para.

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f pvc-dynamic.yaml && kubectl get pvc,pv
```

Output:

```
persistentvolumeclaim/data created
data   Bound   pvc-3f2a1b   1Gi   RWO   nfs-dynamic
```

Matlab: Realistic format: provisioner ne PV khud banaya aur PVC Bound ho gaya. Apne cluster par provisioner ke hisaab se naam/IP mukhtalif honge.

## Audit note

Gap tha: NFS dynamic provisioner ka poora workflow. Realistic label ke saath add kar diya hai.
