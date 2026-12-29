# Projected Volume, fsGroup Aur subPath Trap

Application ko aksar kai cheezein file ki shakal mein chahiye hoti hain: ConfigMap, Secret, apna naam, service account token. Projected volume in sab ko ek hi directory mein jod deta hai. Lab mein ConfigMap, dummy Secret aur downward API teeno ek projected volume mein mount kiye, aur teeno files ek jagah nazar aayein. Ye volume tmpfs par hota hai aur read-only, yani RAM par, disk par secret nahi likha jata.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: projected-pod
spec:
  securityContext:
    fsGroup: 2000
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","ls -l /etc/app; sleep 3600"]
    volumeMounts:
    - name: config
      mountPath: /etc/app
      readOnly: true
  volumes:
  - name: config
    projected:
      sources:
      - configMap:
          name: app-config
      - secret:
          name: dummy-secret
      - downwardAPI:
          items:
          - path: pod-name
            fieldRef:
              fieldPath: metadata.name
```

## Step 2 — Dev Machine

```bash
kubectl create configmap app-config --from-literal=mode=demo && kubectl create secret generic dummy-secret --from-literal=password=dummy
```

Output:

```
configmap/app-config created
secret/dummy-secret created
```

Sirf dummy secret istemal karein, asal secret kabhi nahi.

## Step 3 — Dev Machine

```bash
kubectl apply -f projected.yaml && kubectl exec projected-pod -- ls -l /etc/app
```

Output:

```
pod/projected-pod created
total 0
lrwxrwxrwx 1 root 2000 11 mode -> ..data/mode
lrwxrwxrwx 1 root 2000 15 password -> ..data/password
lrwxrwxrwx 1 root 2000 14 pod-name -> ..data/pod-name
```

Teeno sources ek directory mein, group fsGroup 2000.

## Step 4 — Dev Machine

```bash
kubectl exec projected-pod -- df -h /etc/app
```

Output:

```
Filesystem                Size      Used Available Use% Mounted on
tmpfs                    100.0M        0    100.0M   0% /etc/app
```

Projected volume tmpfs yani RAM par hai, read-only.

## Yaad rakhein

To projected volume kai sources ek directory mein, fsGroup permissions theek karta hai, subPath par directory banne ka trap yaad rakhein. Agle aur aakhri topic mein local PV aur backup ki seed line dekhenge.
