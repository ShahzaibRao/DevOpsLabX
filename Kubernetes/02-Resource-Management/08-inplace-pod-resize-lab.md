# In-Place Pod Resize, Bina Restart Resources Badalna

In-place ka matlab hai wahin ke wahin, baghair Pod ko restart kiye us ki CPU aur memory badal dena. Aam tor par resources badalne ka matlab tha Pod delete karo, naya banao, application band, connection tootte. Resize is masle ko hal karta hai: chalta hua Pod, wohi container, sirf resources badal jate hain.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par maujood hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur PID mukhtalif honge.

## Step 1 — Chalta hua Pod dekhein (Dev Machine)

Is lab ke liye pehle lab wala `res-pod` istemal karte hain, requests CPU `100m`, limits CPU `500m`:

```bash
kubectl get pods
kubectl describe pod res-pod
```

Output ka ahem hissa:

```
NAME      READY   STATUS    RESTARTS   AGE
res-pod   1/1     Running   0          10m
    Limits:
      cpu:     500m
      memory:  256Mi
    Requests:
      cpu:        100m
      memory:     128Mi
```

## Step 2 — Resize subresource se resources badlein (Dev Machine)

```bash
kubectl patch pod res-pod --subresource resize -p '{"spec":{"containers":[{"name":"web","resources":{"requests":{"cpu":"200m"},"limits":{"cpu":"600m"}}}]}}'
```

Output:

```
pod/res-pod patched
```

## Step 3 — Nayi values aur restart count dekhein (Dev Machine)

```bash
kubectl describe pod res-pod
kubectl get pods
```

Output ka ahem hissa:

```
    Limits:
      cpu:     600m
      memory:  256Mi
    Requests:
      cpu:        200m
      memory:     128Mi
    Restart Count:  0
NAME      READY   STATUS    RESTARTS   AGE
res-pod   1/1     Running   0          11m
```

Matlab: CPU request `100m` se `200m` aur limit `500m` se `600m` ho gayi, lekin Restart Count ab bhi `0` hai. Container wohi ka wohi chalta raha, application band nahi hui.

## Step 4 — Host par nayi limit ka saboot (Worker Node)

```bash
sudo crictl ps
cat /proc/<pid>/cgroup
cat cpu.max
```

Output:

```
60000 100000
```

Matlab: host par cgroup ki `cpu.max` file bhi nayi `600m` limit ke mutabiq badal gayi hai. YAML se le kar kernel ki file tak, resize asal mein laagu hua hai, sirf kagaz par nahi.

## Yaad rakhein

Resize har surat mein nahi hota: node par itni jagah honi chahiye ke nayi request poori ho sake, aur kuch resources ki tabdeeli par container restart bhi ho sakta hai. Phir bhi, chalte Pod ke resources bina downtime badalna production mein bohat bari sahulat hai.

## Chapter ka khulasa

Is chapter mein hum ne dekha: request scheduler ka hisaab aur ladai mein hissa hai, limit cgroup ki deewar hai, QoS darja requests aur limits se khud banta hai, zyada request Pod ko Pending mein atka deti hai, memory limit OOMKilled karti hai, CPU limit throttling karti hai, ephemeral storage aur eviction node ki disk aur dabao ka faisla hain, aur in-place resize bina restart resources badal deta hai.
