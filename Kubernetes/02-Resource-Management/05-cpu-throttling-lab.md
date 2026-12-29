# CPU Throttling, Pod Marta Nahi Ruk Ruk Kar Chalta Hai

CPU limit cross karne par Pod marta nahi, ruk ruk kar chalta hai. Is rukne ko CPU throttling kehte hain. Production mein ye is liye khatarnaak hai ke application slow ho jati hai lekin koi error nahi aata, koi restart nahi hota, aur log application ko qasoorwaar thehrate rehte hain, halanke asal wajah CPU limit hoti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par maujood hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur PID mukhtalif honge.

## Step 1 — CPU jalane wale Pod ki YAML (Dev Machine)

`throttle-pod.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: throttle-pod
spec:
  containers:
  - name: burn
    image: busybox:1.36
    command: ["sh", "-c", "while true; do :; done"]
    resources:
      requests: {cpu: "100m", memory: "64Mi"}
      limits: {cpu: "100m", memory: "64Mi"}
```

Ye khaali loop jitni CPU mile utni kha jata hai, lekin limit sirf `100m` hai.

## Step 2 — Pod banayein (Dev Machine)

```bash
kubectl apply -f throttle-pod.yaml
kubectl get pods
```

Output:

```
pod/throttle-pod created
NAME           READY   STATUS    RESTARTS   AGE
throttle-pod   1/1     Running   0          30s
```

Pod Running hai, koi error nahi. Lekin andar kya ho raha hai?

## Step 3 — Container ke andar throttling ka saboot (Dev Machine se, container ke andar)

```bash
kubectl exec throttle-pod -- cat /sys/fs/cgroup/cpu.stat
kubectl exec throttle-pod -- cat /sys/fs/cgroup/cpu.max
kubectl exec throttle-pod -- cat /sys/fs/cgroup/memory.max
```

Output:

```
usage_usec 3012456
user_usec 2987110
system_usec 25346
nr_periods 312
nr_throttled 257
throttled_usec 23027174
10000 100000
67108864
```

Matlab: `cpu.max` mein `10000 100000` hai, matlab har 100000 microseconds ke period mein container sirf 10000 microseconds CPU le sakta hai, yehi `100m` limit hai. Hissa khatam ho jaye to kernel container ko baaki period ke liye rok deta hai. `nr_throttled 257` batata hai ke ye rukawat 257 martaba lagi, aur `throttled_usec 23027174` matlab kul 23 second se zyada container roka gaya. `memory.max` mein `67108864` bytes matlab `64Mi`, hamari memory limit.

## Step 4 — Host par bhi wohi saboot (Worker Node)

```bash
sudo crictl ps
sudo crictl inspect <container-id> | grep -i -m2 '"pid"'
cat /proc/<pid>/cgroup
```

Output ka ahem hissa:

```
"pid": 9937
0::/kubepods.slice/kubepods-pod<uid>.slice/cri-containerd-<id>.scope
```

Us cgroup folder mein:

```bash
cat cpu.max
cat memory.max
cat cpu.weight
grep throttled cpu.stat
```

Output:

```
10000 100000
67108864
17
nr_throttled 337
throttled_usec 30118452
```

Matlab: ye Pod Guaranteed hai, is liye cgroup seedha `kubepods.slice` ke neeche hai, `kubepods-burstable.slice` ke neeche nahi. Host par bhi wohi `cpu.max` aur `memory.max` hain jo container ke andar nazar aaye thay, aur `nr_throttled` yahan bhi barh raha hai. Cgroup files bina sudo parhi ja sakti hain, sudo sirf `crictl` ke liye chahiye.

## Yaad rakhein

Application slow ho, error koi na ho, restart koi na ho, to `cpu.stat` mein `nr_throttled` zaroor check karein. Throttling nazar aaye to ya CPU limit barhayein ya limit hata kar sirf request rakhein.
