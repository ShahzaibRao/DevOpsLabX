# Config Aur Secret Volume Mounts, tmpfs Par Files

Pichle topics mein ConfigMap aur Secret environment variable se Pod mein diye. Lekin bohat si applications configuration file maangti hain, masalan nginx.conf, ya TLS certificate ki file. Environment variable wahan kaam nahi karta. Is ke liye volume mount hai: ConfigMap ya Secret ko volume bana kar container ke andar ek directory par mount kar dein, har key ek file ban jati hai, key ka naam file ka naam, value file ka content. Application file parhti hai, usay pata bhi nahi ke peeche Kubernetes object hai.

Andar ki kahani samjhein, kyun ke yahan host-level saboot hai. Jab Pod node par start hota hai to kubelet ConfigMap aur Secret ka data API server se le kar node par ek tmpfs mount mein rakhta hai. tmpfs yani RAM par bana filesystem, disk par nahi. Perform kar ke container ke andar df chalaya to mount tmpfs nazar aaya. Is ka faida khaas tor par Secret ke liye hai: hassas data node ki disk par saada file ban kar nahi parta, Pod khatam to RAM wala mount bhi khatam. Host par ye jagah kubelet ke Pod folder mein volumes ke neeche hoti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka (etcd encryption, External/Sealed Secrets) wahan saaf likha hai ke ye format ki misal hai. Sirf dummy secret istemal karein, asal password kabhi nahi. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mount-demo
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","sleep 3600"]
    volumeMounts:
    - name: config
      mountPath: /etc/app-config
      readOnly: true
    - name: secret
      mountPath: /etc/app-secret
      readOnly: true
  volumes:
  - name: config
    configMap:
      name: app-config
  - name: secret
    secret:
      secretName: app-secret
      defaultMode: 0400
  restartPolicy: Never
```

## Step 2 — Dev Machine

```bash
kubectl apply -f mount-demo.yaml && kubectl exec mount-demo -- ls -la /etc/app-config
```

Output:

```
pod/mount-demo created
total 0
drwxrwxrwx    3 root     root            80 Dec 29 08:00 .
drwxr-xr-x    1 root     root          4096 Dec 29 08:00 ..
drwxr-xr-x    2 root     root            60 Dec 29 08:00 ..2026_12_29_08_00_00.123456789
lrwxrwxrwx    1 root     root            31 Dec 29 08:00 ..data -> ..2026_12_29_08_00_00.123456789
lrwxrwxrwx    1 root     root            13 Dec 29 08:00 APP_MODE -> ..data/APP_MODE
lrwxrwxrwx    1 root     root            14 Dec 29 08:00 LOG_LEVEL -> ..data/LOG_LEVEL
lrwxrwxrwx    1 root     root            13 Dec 29 08:00 app.properties -> ..data/app.properties
```

Har key ek file hai aur asal mein ..data symlink ke zariye timestamp folder tak jati hai. (Timestamp format ki misal hai.)

## Step 3 — Dev Machine

```bash
kubectl exec mount-demo -- df -h /etc/app-secret && kubectl exec mount-demo -- ls -l /etc/app-secret/password
```

Output:

```
Filesystem                Size      Used Available Use% Mounted on
tmpfs                     1.9G         0      1.9G   0% /etc/app-secret
lrwxrwxrwx    1 root     root            15 Dec 29 08:00 /etc/app-secret/password -> ..data/password
```

Secret mount tmpfs yani RAM par hai, disk par nahi. Size node ki RAM par munhasir hai, format ki misal hai.

## Step 4 — Worker Node

```bash
sudo ls /var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~secret/secret/ && sudo mount | grep app-secret
```

Output:

```
..2026_12_29_08_00_00.123456789  ..data  password
tmpfs on /var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~secret/secret type tmpfs (rw,relatime)
```

Host par asal jagah kubelet ke Pod folder mein hai aur mount tmpfs hai. Pod UID apne cluster se lein: kubectl get pod mount-demo -o jsonpath='{.metadata.uid}'

## Step 5 — Dev Machine

```bash
kubectl exec mount-demo -- cat /etc/app-config/APP_MODE
```

Output:

```
production
```

File ka content ConfigMap ki value hai.

## Yaad rakhein

To volume mount ConfigMap aur Secret ko file bana kar deta hai, peeche tmpfs hai, ..data symlink update ko atomic banata hai, aur permissions defaultMode se tay hoti hain. Agle topic mein stringData aur data ka farq dekhenge, ke Secret likhte waqt saada text kahan likha jata hai.
