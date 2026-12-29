# startupProbe, Dair Se Shuru Hone Wali Application

Ek application hai jo shuru hone mein 20 second leti hai, kabhi zyada bhi. Agar liveness probe pehle din se sakht rakha to wo shuru hoti hui application ko hi maar dega, container restart, phir wahi 20 second, phir restart. Application kabhi tayyar hi nahi hogi. Aur agar liveness ko dheela kar dein taake shuruaat ko waqt mile, to baad mein asal atakne par bhi dair se pata chalega. Ye uljhan startupProbe hal karta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: startup-pod
  labels:
    app: startup
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "sleep 20; touch /tmp/ready; echo app-started; sleep 3600"]
    startupProbe:
      exec:
        command: ["test", "-f", "/tmp/ready"]
      periodSeconds: 5
      failureThreshold: 12
    livenessProbe:
      exec:
        command: ["test", "-f", "/tmp/ready"]
      periodSeconds: 5
      failureThreshold: 3
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f startup.yaml && kubectl get pods -w
```

Output:

```
pod/startup-pod created
startup-pod   0/1   Running   0   10s
startup-pod   1/1   Running   0   25s
```

Matlab: 20 second ki shuruaat ke bawajood restart 0, Pod ready ho gaya.

## Step 3 — Command (Dev Machine)

```bash
kubectl logs startup-pod
```

Output:

```
app-started
```

Matlab: Application apna waqt le kar tayyar hui, beech mein mari nahi.

## Recap

Agle topic mein probe ki 4 types aur un ki timing ka poora hisaab dekhenge, ke initialDelay, period aur threshold mil kar asal mein kitna waqt banate hain.
