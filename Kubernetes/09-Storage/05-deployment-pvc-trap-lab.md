# Deployment Ke Saath PVC, Scaling Ka Trap

Ek aam ghalti: Deployment banaya, us ke Pod mein PVC laga diya, replicas 3 kar diye. Ab teeno Pods ek hi PVC mount karne ki koshish karte hain. Agar storage ReadWriteOnce hai to sirf ek node par mount hoga, baaki Pods atak jayenge, Multi-Attach error aayega. Aur agar mount ho bhi jaye to teeno ek hi data par likhenge, data kharab hoga.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: trap-web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: trap-web
  template:
    metadata:
      labels:
        app: trap-web
    spec:
      containers:
      - name: app
        image: nginx:alpine
        volumeMounts:
        - name: data
          mountPath: /data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: pvc-demo
```

## Step 2 — Dev Machine

```bash
kubectl apply -f trap.yaml && kubectl get pods -l app=trap-web
```

Output:

```
deployment.apps/trap-web created
NAME                        READY   STATUS              RESTARTS   AGE
trap-web-6f8b9c7d5-abc12    1/1     Running             0          30s
trap-web-6f8b9c7d5-def34    0/1     ContainerCreating   0          30s
trap-web-6f8b9c7d5-ghi56    0/1     ContainerCreating   0          30s
```

Ek Pod chala, baaki PVC mount par atke. Format ki misal hai.

## Step 3 — Dev Machine

```bash
kubectl describe pod trap-web-6f8b9c7d5-def34 | grep -A2 Events
```

Output:

```
Events:
  Warning  FailedAttachVolume  attachdetach-controller  Multi-Attach error for volume "pvc-demo" Volume is already used by pod(s) trap-web-6f8b9c7d5-abc12
```

Multi-Attach error trap ki pehchan hai. Format ki misal hai.

## Yaad rakhein

To Deployment aur PVC ka mel scaling par toot jata hai. Agle topic mein CSI architecture samjhenge, ke storage driver Kubernetes se judta kaise hai.
