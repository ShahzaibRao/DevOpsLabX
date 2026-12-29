# hostPath, Node Ki Directory Pod Mein

hostPath node ki asal directory Pod mein mount karta hai. Data Pod delete ke baad bhi node par rehta hai, lekin Pod doosre node par gaya to data wahan nahi milega, aur security ka khatra alag hai. Asal capture mein host par file mili aur Pod se wohi parhi gayi.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `9.3 hostPath__A_Double-Edged_Sword.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [02-hostpath-lab.md](../09-Storage/02-hostpath-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata: {name: hostpath-pod}
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","echo host-data > /data/host.txt; sleep 3600"]
    volumeMounts: [{name: host, mountPath: /data}]
  volumes:
  - name: host
    hostPath: {path: /tmp/hostpath-demo, type: DirectoryOrCreate}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f hostpath.yaml && kubectl get pod hostpath-pod -o wide
```

Output:

```
pod/hostpath-pod created
hostpath-pod   1/1   Running   0   10s   10.244.1.50   worker-1
```

Matlab: Pod kis node par hai ye dekhna zaroori hai, data usi node ka hai.

## Step 2 — Command (Worker Node)

```bash
ls /tmp/hostpath-demo && cat /tmp/hostpath-demo/host.txt
```

Output:

```
host.txt
host-data
```

Matlab: Host par asal file maujood hai. Pod delete kar do, file phir bhi rahegi, lekin sirf isi node par.

## Audit note

Cover hai.

## Asal captured proof — hostPath deception (2026-12-29)

[Dev Machine] Pod pehle ek worker node par chalaya, hostPath par `proof.txt` likha:

```
written-on-node-01
```

[Dev Machine] Wahi Pod doosre worker node par chalaya, wahi path parha:

```
cat: can't open 'proof.txt': No such file or directory
exit code 1
```

Matlab: hostPath node ka apna folder hai. Pod node badle to data wahan nahi milta, yehi hostPath deception hai. Data chahiye jo Pod ke saath chale to PVC istemal karo.
