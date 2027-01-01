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

## End-To-End: NodePort Ke Peeche PVC Wala App

Storage aur Service ko jor kar poora safar dekhein: PVC wala Deployment bahar NodePort se khule, data likha jaye, Pod delete ho, naya Pod wohi data bahar dikhaye. Dono hisse asal capture mein alag alag hue thay: NodePort 30614 dono nodes par chala, aur PVC ka data Pod delete ke baad barqarar raha.

YAML file (Dev Machine):

```yaml
apiVersion: v1
kind: Service
metadata: {name: website-svc}
spec:
  type: NodePort
  selector: {app: nginx}
  ports:
  - {port: 80, targetPort: 80, nodePort: 30614}
```

Command (Dev Machine):

```bash
kubectl apply -f service-node-port.yaml && kubectl get svc website-svc
```

Output:

```
service/website-svc created
website-svc   NodePort   10.102.35.61   <none>   80:30614/TCP
```

Phir kisi bhi node ke IP par bahar se check karein, node IP apne cluster ka lagayein. Command (Dev Machine):

```bash
curl -s http://<node-ip>:30614
```

Matlab: Bahar se wohi data nazar aata hai jo PVC par likha tha. Pod delete kar ke naya Pod aaye to bhi wohi data milega, kyun ke PVC wohi hai. Bas scaling par ReadWriteOnce wala trap yaad rakhein jo upar dekha.


## Yaad rakhein

To Deployment aur PVC ka mel scaling par toot jata hai. Agle topic mein CSI architecture samjhenge, ke storage driver Kubernetes se judta kaise hai.
