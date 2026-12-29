# Lifecycle Hooks, postStart Aur preStop

Purani file postStart mein user banati hai aur preStop mein sleep kar ke graceful band hona dikhati hai. Asal capture mein postStart ne file likhi, aur preStop sleep 10 ki wajah se delete ko 11.9 second lage, grace period 30 second ke andar. Hook container ke andar chalta hai, kubelet usay bulata hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `7.3 Mastering_Lifecycle_Hooks.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [05-lifecycle-hooks-lab.md](../06-Health-Probes/05-lifecycle-hooks-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata: {name: hook-pod}
spec:
  terminationGracePeriodSeconds: 30
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","echo main-started; trap 'echo sigterm; exit 0' TERM; while true; do sleep 1; done"]
    lifecycle:
      postStart:
        exec: {command: ["sh","-c","echo postStart-ran > /tmp/poststart.txt; date >> /tmp/poststart.txt"]}
      preStop:
        exec: {command: ["sh","-c","echo preStop-starting; sleep 10; echo preStop-done"]}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f hook.yaml
```

Output:

```
pod/hook-pod created
```

Matlab: Pod ban gaya.

## Step 2 — Command (Dev Machine)

```bash
kubectl exec hook-pod -- cat /tmp/poststart.txt
```

Output:

```
postStart-ran
Tue Dec 29 03:07:52 UTC 2026
```

Matlab: postStart container start hotay hi chala. Purani file isi jagah user banati thi, tareeqa ek hi hai.

## Step 3 — Command (Dev Machine)

```bash
time kubectl delete pod hook-pod
```

Output:

```
pod "hook-pod" deleted
real    0m11.909s
```

Matlab: Delete 12 second ruka: preStop sleep 10 + SIGTERM handling. Yehi graceful shutdown ka waqt hai.

## Audit note

Cover hai, postStart user-banana wala variant script mein note kar diya hai.
