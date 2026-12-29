# emptyDir, Pod Ke Saath Jeene Marne Wali Jagah

emptyDir Pod bante hi khaali milta hai aur Pod delete hotay hi khatam. Container restart ho jaye to data rehta hai, Pod gaya to data gaya. Purani file web root emptyDir par rakh kar index likhti hai aur container kill kar ke data barqarar dikhati hai. Asal capture mein host par kubelet ke Pod folder mein wohi file mili, aur medium Memory par tmpfs 50M dikha.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `9.1 Kubernetes__The_emptyDir_Volume.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [01-emptydir-shared-memory-lab.md](../09-Storage/01-emptydir-shared-memory-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata: {name: storage-pod}
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ["sh","-c","echo shared-data > /shared/data.txt; sleep 3600"]
    volumeMounts:
    - {name: shared, mountPath: /shared}
    - {name: cache, mountPath: /cache}
  volumes:
  - {name: shared, emptyDir: {}}
  - {name: cache, emptyDir: {medium: Memory, sizeLimit: 50Mi}}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f emptydir.yaml && kubectl exec storage-pod -- df -h /cache /shared
```

Output:

```
pod/storage-pod created
Filesystem      Size  Used Avail Use% Mounted on
tmpfs          50.0M     0 50.0M   0% /cache
/dev/root       29.5G  ...  ...  ... /shared
```

Matlab: Cache RAM par hai tmpfs 50M, shared disk par hai. Ye asal capture hai.

## Step 2 — Command (Worker Node)

```bash
sudo ls /var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~empty-dir/shared/ && sudo cat /var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~empty-dir/shared/data.txt
```

Output:

```
data.txt
shared-data
```

Matlab: Host par saboot: emptyDir asal mein node ki is directory mein rehta hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl delete pod storage-pod
```

Output:

```
pod "storage-pod" deleted
```

Matlab: Pod gaya, emptyDir bhi gaya. Container kill karne se data rehta hai, Pod delete se nahi.

## Audit note

Cover hai, port-forward/kill wala variant note kar diya hai.
