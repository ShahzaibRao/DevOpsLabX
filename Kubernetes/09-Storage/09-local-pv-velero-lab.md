# Local PV, Topology Aur Backup Ki Seed Line

Aakhri topic mein local PV ki baat. Kabhi node ki apni tez disk, NVMe, application ko chahiye hoti hai, database jaisi cheez ke liye. Local PV node ki local disk ko PV bana deta hai. Lekin is ke saath nodeAffinity lazmi hai, kyun ke data usi node par hai, Pod ko bhi wahin jana pare ga. Scheduler ko ye batana parta hai ke ye PV kis node ka hai, warna Pod doosre node par chala jayega aur volume mount nahi hoga.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv-node1
spec:
  capacity:
    storage: 10Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage
  local:
    path: /mnt/disks/ssd1
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - node-01
```

## Step 2 — Dev Machine

```bash
kubectl apply -f local-pv.yaml && kubectl get pv local-pv-node1
```

Output:

```
persistentvolume/local-pv-node1 created
NAME             CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS
local-pv-node1   10Gi       RWO            Retain           Available           local-storage
```

Local PV nodeAffinity ke saath bana. Node ka naam apne cluster ke mutabiq rakhein.

## Yaad rakhein

To storage chapter mukammal hua: emptyDir se local PV tak, har volume ki jagah aur hadd saaf hai. Agle chapter mein Configuration aur Secrets ki duniya khulegi.
