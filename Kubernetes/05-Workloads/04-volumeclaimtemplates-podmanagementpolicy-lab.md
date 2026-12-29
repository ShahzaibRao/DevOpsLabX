# volumeClaimTemplates, Har Pod Ki Apni Disk

StatefulSet ki pehchan adhoori hai jab tak data bhi usi pehchan ke saath na bandha ho. volumeClaimTemplates har Pod ke liye alag PVC banata hai jo Pod delete hone par bhi rehti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`web-statefulset-data.yaml` file banayein:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: web-headless
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: busybox:1.36
        command: ["sh", "-c", "echo hello-from-$(hostname) > /data/msg.txt; sleep 3600"]
        volumeMounts:
        - name: data
          mountPath: /data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 100Mi
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f web-statefulset-data.yaml
kubectl get pvc
```

Output:

```
statefulset.apps/web created
NAME         STATUS   VOLUME   CAPACITY   ACCESS MODES   AGE
data-web-0   Bound    <pv>     100Mi      RWO            40s
data-web-1   Bound    <pv>     100Mi      RWO            25s
data-web-2   Bound    <pv>     100Mi      RWO            10s
```

Matlab: Har Pod ke liye alag PVC bani, naam data-web-0, data-web-1, data-web-2. Note: is lab cluster mein StorageClass nahi thi, volumes pehle se tayyar thay; production mein aam tor par StorageClass se volume khud provision hota hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl exec web-1 -- cat /data/msg.txt
```

Output:

```
hello-from-web-1
```

Matlab: web-1 ne apni disk par apna naam likha.

## Step 4 — Command (Dev Machine)

```bash
kubectl delete pod web-1
kubectl exec web-1 -- cat /data/msg.txt
```

Output:

```
pod "web-1" deleted from default namespace
hello-from-web-1
```

Matlab: Pod naya bana lekin wahi PVC judi aur data barqarar raha.

## Step 5 — Command (Dev Machine)

```bash
kubectl scale statefulset web --replicas=1
kubectl get pvc
```

Output:

```
statefulset.apps/web scaled
NAME         STATUS   VOLUME   CAPACITY   ACCESS MODES   AGE
data-web-0   Bound    <pv>     100Mi      RWO            5m
data-web-1   Bound    <pv>     100Mi      RWO            5m
data-web-2   Bound    <pv>     100Mi      RWO            5m
```

Matlab: Scale down par Pods gaye lekin PVCs Bound rahi, data mehfooz hai.

## Step 6 — Command (Dev Machine)

```bash
# podManagementPolicy: Parallel ke saath dobara banayein
kubectl get pods -l app=web
```

Output:

```
NAME    READY   STATUS              RESTARTS   AGE
web-0   0/1     ContainerCreating   0          3s
web-1   0/1     ContainerCreating   0          3s
web-2   0/1     ContainerCreating   0          3s
```

Matlab: Parallel policy mein teeno ek saath banna shuru hue, tartib ki pabandi nahi rahi.

## Recap

Aakhir mein podManagementPolicy dekhte hain. Default OrderedReady hai, Pods tartib se bante hain. Agar policy Parallel kar dein to teeno Pods ek saath ContainerCreating mein chale jate hain, tartib ki pabandi khatam. Jahan tartib zaroori nahi, wahan Parallel se start tez ho jata hai. Agle topic mein Job dekhenge, jo chal kar khatam ho jane wala kaam hai.
