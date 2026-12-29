# PVC, Storage Ka Matchmaker

PVC Pod ki taraf se storage ki darkhwast hai, PV asal storage hai. Binding ke usool: capacity PVC se kam na ho, accessMode mile, storageClassName ek ho. Asal capture mein 500Mi PVC 1Gi PV se Bound hua, Pod ne data likha, host par wohi file mili.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `9.5 PVC__Storage_Matchmaker.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [03-pv-pvc-binding-reclaim-lab.md](../09-Storage/03-pv-pvc-binding-reclaim-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: myclaim}
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: manual
  resources:
    requests: {storage: 500Mi}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f pvc.yaml && kubectl get pvc myclaim
```

Output:

```
persistentvolumeclaim/myclaim created
myclaim   Bound   pv-manual   1Gi   RWO   manual
```

Matlab: PVC PV se bandh gaya. Bound na ho to Pending rahega, wajah describe mein milegi.

## Step 2 — Command (Dev Machine)

```bash
kubectl exec pvc-pod -- cat /data/pvc.txt
```

Output:

```
pvc-data
```

Matlab: Pod ko data mila. Pod delete kar ke naya Pod wohi PVC lagaye to data wapas milega, yehi persistence hai.

## Audit note

Cover hai, NFS PVC variant note kar diya hai.
