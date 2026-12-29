# Ephemeral Storage, Pod Ki Aarzi Disk Aur Eviction

Ephemeral ka matlab hai aarzi, jo Pod ke saath banta hai aur Pod ke saath khatam ho jata hai. Pod ki writable layer, container ke logs aur `emptyDir`, ye sab node ki asal disk par rehte hain. Ek Pod logs likh likh kar poori disk bhar de to node par baaki Pods bhi marne lagte hain, isi liye ephemeral storage par bhi request aur limit lag sakti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par maujood hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur PID mukhtalif honge.

## Step 1 — Ephemeral storage wale Pod ki YAML (Dev Machine)

`eph-pod.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: eph-pod
spec:
  containers:
  - name: web
    image: nginx:alpine
    resources:
      requests:
        ephemeral-storage: "100Mi"
      limits:
        ephemeral-storage: "200Mi"
```

## Step 2 — Pod banayein aur describe dekhein (Dev Machine)

```bash
kubectl apply -f eph-pod.yaml
kubectl describe pod eph-pod
```

Output ka ahem hissa:

```
pod/eph-pod created
    Limits:
      ephemeral-storage:  200Mi
    Requests:
      ephemeral-storage:  100Mi
```

Matlab: request scheduler ko batati hai ke is Pod ke liye node ki disk par `100Mi` jagah pakki samjho, aur limit `200Mi` se aage Pod ki aarzi disk nahi barh sakti.

## Step 3 — Limit cross ho to kya hota hai (Dev Machine)

Agar Pod apni ephemeral storage limit se aage barh jaye, ya node ki disk dabao mein aa jaye, to kubelet Pod ko node se nikaal deta hai. Ise eviction kehte hain:

```bash
kubectl get pods
kubectl describe pod eph-pod
```

Output is shakal mein nazar aata hai:

```
NAME      READY   STATUS    RESTARTS   AGE
eph-pod   0/1     Evicted   0          5m
```

```
Status:       Failed
Reason:       Evicted
Message:      The node was low on resource: ephemeral-storage. Container web was using 214748Ki, which exceeds its request of 100Mi.
```

Matlab: `Evicted` status aur message saaf batate hain ke wajah disk hai, application ka crash nahi. Evicted Pod khud wapas nahi aata; agar Pod kisi controller ke neeche ho to controller naya Pod bana deta hai.

## Yaad rakhein

Logs aur `emptyDir` wale Pods par ephemeral storage ki request aur limit zaroor lagayein, warna ek Pod poori node ki disk bhar kar sab ko gira sakta hai. Disk dabao mein kubelet pehle un Pods ko nikaalta hai jo apni request se zyada istemal kar rahe hon, aur QoS darja bhi faisle mein shamil hota hai.
