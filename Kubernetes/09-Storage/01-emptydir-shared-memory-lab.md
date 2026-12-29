# emptyDir, Pod Ke Saath Janam Pod Ke Saath Khatam

Container ka filesystem aarzi hai. Container restart ho to likhi hui files gayab. Aur do containers ek hi Pod mein hon to ek ki file doosra dekh hi nahi sakta, har ek ka apna filesystem hai. Is chapter mein storage samjhenge, aur pehla volume emptyDir hai. Ye Pod ke saath banta hai, Pod ke saath khatam ho jata hai, lekin Pod ke saare containers isay saanjha istemal kar sakte hain.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-pod
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ["sh","-c","echo shared-data > /data/data.txt; sleep 3600"]
    volumeMounts:
    - name: shared
      mountPath: /data
  - name: reader
    image: busybox:1.36
    command: ["sh","-c","sleep 3600"]
    volumeMounts:
    - name: shared
      mountPath: /data
  volumes:
  - name: shared
    emptyDir: {}
---
apiVersion: v1
kind: Pod
metadata:
  name: ram-pod
spec:
  containers:
  - name: cache
    image: busybox:1.36
    command: ["sh","-c","sleep 3600"]
    volumeMounts:
    - name: cache
      mountPath: /cache
  volumes:
  - name: cache
    emptyDir:
      medium: Memory
      sizeLimit: 50Mi
```

## Step 2 — Dev Machine

```bash
kubectl apply -f emptydir.yaml && kubectl exec shared-pod -c reader -- cat /data/data.txt
```

Output:

```
pod/shared-pod created
pod/ram-pod created
shared-data
```

Writer ki file reader ne parh li, volume saanjha hai.

## Step 3 — Dev Machine

```bash
kubectl exec ram-pod -- df -h /cache
```

Output:

```
Filesystem                Size      Used Available Use% Mounted on
tmpfs                    50.0M         0     50.0M   0% /cache
```

medium Memory par volume RAM yani tmpfs par hai.

## Step 4 — Worker Node

```bash
sudo ls /var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~empty-dir/shared/ && sudo cat /var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~empty-dir/shared/data.txt
```

Output:

```
data.txt
shared-data
```

Host par asal file kubelet ke Pod folder mein hai. Pod UID apne cluster se lein: kubectl get pod shared-pod -o jsonpath='{.metadata.uid}'

## Step 5 — Dev Machine

```bash
kubectl describe pod big-emptydir | grep -A3 Events
```

Output:

```
  Warning  Evicted  kubelet  Usage of EmptyDir volume "data" exceeds the limit "10Mi"
```

sizeLimit 10Mi par 20Mi likha to Pod Evicted ho gaya.

## Yaad rakhein

To emptyDir Pod ki zindagi tak ka saanjha folder hai, disk par ya RAM par. Agle topic mein hostPath dekhenge, jo node ki asal directory Pod mein le aata hai, faida bhi hai aur khatra bhi.
