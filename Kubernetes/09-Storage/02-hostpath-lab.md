# hostPath, Node Ki Directory Pod Mein, Khatra Bhi

Pichle topic mein emptyDir dekha jo Pod ke saath khatam ho jata hai. Kabhi node ki asal directory Pod ke andar chahiye hoti hai, masalan node ke logs parhne ke liye ya Docker socket tak pohanchne ke liye. hostPath yehi karta hai, node ka path seedha container mein mount kar deta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostpath-pod
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","cat /host-data/hello.txt; sleep 3600"]
    volumeMounts:
    - name: host-data
      mountPath: /host-data
      readOnly: true
  volumes:
  - name: host-data
    hostPath:
      path: /srv/app-data
      type: DirectoryOrCreate
```

## Step 2 — Worker Node

```bash
sudo mkdir -p /srv/app-data && echo host-hello | sudo tee /srv/app-data/hello.txt
```

Output:

```
host-hello
```

Node par asal file banayi.

## Step 3 — Dev Machine

```bash
kubectl apply -f hostpath.yaml && kubectl logs hostpath-pod
```

Output:

```
pod/hostpath-pod created
host-hello
```

Container ne node ki file parh li.

## Step 4 — Dev Machine

```bash
kubectl describe pod hostpath-pod | grep -A2 Volumes
```

Output:

```
Volumes:
  host-data:
    Type:          HostPath (bare host directory volume)
```

Describe mein volume ki type HostPath saaf nazar aati hai.

## Yaad rakhein

To hostPath node ka darwaza hai, agent ke liye faida, application ke liye khatra. Agle topic mein asal persistent storage dekhenge, PV aur PVC, jahan data Pod se azaad zinda rehta hai.
