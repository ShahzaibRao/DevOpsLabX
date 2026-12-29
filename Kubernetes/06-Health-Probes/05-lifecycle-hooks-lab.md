# Lifecycle Hooks, postStart Aur preStop

Container shuru hote hi kuch kaam karwana ho, ya band hone se pehle safai karwani ho, to lifecycle hooks hain. postStart container bante hi chalta hai, preStop container band hone se bilkul pehle. Dono exec command bhi ho sakte hain aur HTTP request bhi. Ye probes se alag hain, probe sehat poochta hai, hook kaam karwata hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hooks-pod
spec:
  terminationGracePeriodSeconds: 30
  containers:
  - name: web
    image: nginx:alpine
    lifecycle:
      postStart:
        exec:
          command: ["sh", "-c", "echo postStart-ran $(date) > /tmp/poststart.txt"]
      preStop:
        exec:
          command: ["sh", "-c", "sleep 10"]
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f hooks.yaml && kubectl exec hooks-pod -- cat /tmp/poststart.txt
```

Output:

```
pod/hooks-pod created
postStart-ran Tue Dec 29 ...
```

Matlab: File container ke andar maujood hai, postStart chala tha. Date aap ke waqt ki hogi.

## Step 3 — Command (Dev Machine)

```bash
time kubectl delete pod hooks-pod
```

Output:

```
pod "hooks-pod" deleted from default namespace
real    0m11.9s
```

Matlab: preStop ke sleep 10 ki wajah se delete ko 11.9 second lage, grace 30 ke andar.

## Recap

preStop ka sab se mashhoor istemal graceful shutdown hai, traffic rukne ka intezaar karna taake chalti hui requests adhoori na marein. Agle aur aakhri topic mein yehi dekhenge, aur wahan ek asal race bhi saamne aayi jo sirf preStop sleep se hal nahi hoti.
