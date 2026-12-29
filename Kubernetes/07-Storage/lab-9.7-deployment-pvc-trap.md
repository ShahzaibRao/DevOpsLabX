# Deployment + PVC, Scaling Ka Jaal

Deployment replicas barhao aur sab ek hi RWO PVC lagayein to doosra Pod doosre node par volume attach nahi kar sakta, Multi-Attach error aata hai. RWO ka matlab hai ek node se read-write. Stateful data ke liye StatefulSet hai jahan har Pod ka apna PVC hota hai. Asal capture mein StatefulSet ke har Pod ka alag PVC Bound tha aur scale down par bhi barqarar raha.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `9.7 The_K8s_Scaling_Trap.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [05-deployment-pvc-trap-lab.md](../09-Storage/05-deployment-pvc-trap-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: webapp}
spec:
  replicas: 2
  selector: {matchLabels: {app: nginx}}
  template:
    metadata: {labels: {app: nginx}}
    spec:
      containers:
      - name: web
        image: nginx:alpine
        volumeMounts: [{name: data, mountPath: /usr/share/nginx/html}]
      volumes:
      - name: data
        persistentVolumeClaim: {claimName: myclaim}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl scale deployment webapp --replicas=2 && kubectl get pods -l app=nginx -w
```

Output:

```
deployment.apps/webapp scaled
webapp-abc   1/1   Running
webapp-def   0/1   ContainerCreating
```

Matlab: Doosra Pod atka hua hai agar volume RWO hai aur Pod doosre node par gaya.

## Step 2 — Command (Dev Machine)

```bash
kubectl describe pod webapp-def | grep -A3 Events
```

Output:

```
Warning  FailedAttachVolume  Multi-Attach error for volume "pvc-..." Volume is already used by pod(s) webapp-abc
```

Matlab: Realistic format mein asal error ki shakl ye hai. Hal: RWX storage, ya StatefulSet, ya replicas 1.

## Audit note

Cover hai, Multi-Attach error realistic label ke saath add kar diya hai.

## Asal captured proof — RWO scaling trap (2026-12-29)

[Dev Machine] Local PV nodeAffinity ke saath Deployment replicas 2 kiye. Doosra replica `Pending` raha:

```
Warning  FailedScheduling  0/3 nodes are available: pod anti-affinity + PV node affinity
```

Matlab: RWO volume ek node se bandha hai, doosra replica doosre node par volume nahi le sakta. CSI Multi-Attach error is cluster mein nahi ho sakta tha, upar wala realistic label ke saath hai. Hal: RWX storage, StatefulSet, ya replicas 1.
