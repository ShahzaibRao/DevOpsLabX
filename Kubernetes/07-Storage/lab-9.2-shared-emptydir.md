# Shared emptyDir, Do Containers Ka Mailbox

Ek hi Pod ke 2 containers ek emptyDir share kar sakte hain: ek likhta hai, doosra parhta hai. Purani file boxone se index likhwa kar boxtwo ke web root mein dikhati hai. Asal capture mein writer ne shared-data likha, reader ne wohi parha.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `9.2 Kubernetes__The_Shared_Mailbox.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [01-emptydir-shared-memory-lab.md](../09-Storage/01-emptydir-shared-memory-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata: {name: empty-multi}
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ["sh","-c","echo shared-data > /shared/data.txt; sleep 3600"]
    volumeMounts: [{name: shared, mountPath: /shared}]
  - name: reader
    image: busybox:1.36
    command: ["sh","-c","sleep 3600"]
    volumeMounts: [{name: shared, mountPath: /shared}]
  volumes:
  - {name: shared, emptyDir: {}}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f shared.yaml
```

Output:

```
pod/empty-multi created
```

Matlab: Dono containers ek Pod mein.

## Step 2 — Command (Dev Machine)

```bash
kubectl exec empty-multi -c reader -- cat /shared/data.txt
```

Output:

```
shared-data
```

Matlab: Reader ko writer ki file mil gayi. Yehi shared mailbox hai, sidecar log pattern isi par banta hai.

## Audit note

Cover hai.

## Asal captured proof — shared mailbox + postStart (2026-12-29)

[Dev Machine] Writer aur reader containers ek hi emptyDir share karte hain, Pod `2/2 Running`:

```
reader: hello-from-writer
postStart hook.txt: postStart-ran
```

Matlab: Ek container ne likha, doosre ne parha, dono ka mailbox ek hi emptyDir hai. postStart hook container start hote hi chal gaya.
