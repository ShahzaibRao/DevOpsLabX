# PersistentVolume NFS Ke Saath, Aur hostPath Ka Dhoka

Purani file ka naam hostPath deception hai lekin andar PV NFS par hai: accessModes, reclaimPolicy aur storageClassName samjhaye gaye hain. Dhoka ye hai ke hostPath PV dekhne mein persistent lagta hai lekin data ek hi node se bandha hota hai. NFS PV network storage hai, kisi bhi node se mil sakta hai. Asal capture mein manual hostPath PV bana, PVC Bound hua, PVC delete par PV Released raha aur data barqarar raha. NFS server is cluster mein nahi tha, NFS wala hissa realistic format mein hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `9.4 Kubernetes_hostPath_Deception.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [03-pv-pvc-binding-reclaim-lab.md](../09-Storage/03-pv-pvc-binding-reclaim-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata: {name: pvone-nfs}
spec:
  capacity: {storage: 1Gi}
  accessModes: [ReadWriteMany]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  nfs:
    server: 192.168.1.50   # apne NFS server ka IP
    path: /srv/nfs/data
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f pv-nfs.yaml && kubectl get pv
```

Output:

```
persistentvolume/pvone-nfs created
NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS
pvone-nfs  1Gi        RWX            Retain           Available           manual
```

Matlab: PV Available hai, abhi kisi PVC se bandha nahi. NFS server ka IP apna lagana hoga, ye realistic format hai.

## Step 2 — Command (Dev Machine)

```bash
kubectl get pv pv-manual
```

Output:

```
pv-manual   1Gi   RWO   Retain   Released   default/pvc-manual   manual
```

Matlab: Ye asal capture hai: PVC delete honay ke baad PV Released, data Retain ki wajah se barqarar. Dobara istemal se pehle claimRef saaf karna parta hai.

## Audit note

Gap tha: NFS PV ki tafseel aur hostPath dhoka wali baat. Lab aur script mein add kar di hai, NFS hissa realistic label ke saath.
