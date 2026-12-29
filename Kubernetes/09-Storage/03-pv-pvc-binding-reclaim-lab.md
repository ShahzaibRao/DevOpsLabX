# PV Aur PVC, Storage Ka Matchmaker

emptyDir Pod ke saath mar jata hai, hostPath node se bandha hai. Database ka data kahan rakhein jo Pod delete honay par bhi bache? Is ka jawab PersistentVolume aur PersistentVolumeClaim hai. PV asal storage hai jo admin ya system deta hai, PVC application ki maang hai, mujhe itni storage chahiye, is access mode mein. Kubernetes dono ko mila kar bandh deta hai, isay binding kehte hain.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /srv/pv-demo
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-demo
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```

## Step 2 — Dev Machine

```bash
kubectl apply -f pv-pvc.yaml && kubectl get pv,pvc
```

Output:

```
persistentvolume/pv-demo created
persistentvolumeclaim/pvc-demo created
NAME                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM
persistentvolume/pv-demo   1Gi        RWO            Retain           Bound    default/pvc-demo
NAME                            STATUS   VOLUME    CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/pvc-demo  Bound    pv-demo   1Gi        RWO
```

PV aur PVC Bound ho gaye.

## Step 3 — Dev Machine

```bash
kubectl delete pvc pvc-demo && kubectl get pv pv-demo
```

Output:

```
persistentvolumeclaim "pvc-demo" deleted
NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS     CLAIM
pv-demo   1Gi        RWO            Retain           Released   default/pvc-demo
```

Retain policy par PV Released hua, data barqarar raha.

## Yaad rakhein

To PV dena hai, PVC maangna hai, binding milan hai, reclaim policy data ki qismat hai. Agle topic mein dekhenge ke PV haath se banana hi na pare, StorageClass khud bana de.
