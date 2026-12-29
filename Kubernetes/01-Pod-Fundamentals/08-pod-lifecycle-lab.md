# Pod Lifecycle, restartPolicy aur CrashLoopBackOff

Pod ki zindagi ke phases hain: `Pending`, `Running`, `Succeeded`, `Failed`, `Unknown`. Lekin `kubectl get pods` mein jo STATUS nazar aata hai wo phase nahi hota, wo container ki halat ki tafseel hoti hai, jaise `CrashLoopBackOff` ya `Init:Error`. Container gir jaye to kya hoga, ye `restartPolicy` tay karta hai: `Always` dobara chalata hai, `OnFailure` sirf fail hone par, `Never` kabhi nahi.

Is lab mein hum girta hua container, backoff, aur teeno restart policies asal cluster par dekhenge.

> **Setup:** `kubectl` Dev Machine par, `crictl` worker node par istemal hoga. Koi package install nahi karna para. Outputs asal cluster par perform kar ke liye gaye hain.

## Step 1 — Girta hua container (Dev Machine)

`crash-pod.yaml` banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash-pod
  labels:
    app: crash-pod
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "echo crashing-now; exit 1"]
```

```bash
kubectl apply -f crash-pod.yaml
kubectl get pods -w
```

Output mein safar kuch is tarah nazar aayega:

```
NAME        READY  STATUS             RESTARTS      AGE
crash-pod   0/1    Error              0             5s
crash-pod   0/1    CrashLoopBackOff   1 (10s ago)   15s
crash-pod   0/1    Error              2 (20s ago)   35s
crash-pod   0/1    CrashLoopBackOff   2 (5s ago)    40s
```

Matlab: container girta hai, kubelet use dobara chalata hai, wo phir girta hai. Har dafa intezar barhta hai: 10 second, 20, 40, aur zyada se zyada 5 minute. Yehi backoff hai, taake girta hua container node ko thaka na de. `Ctrl+C` se watch band karein.

## Step 2 — Describe se wajah parhein (Dev Machine)

```bash
kubectl describe pod crash-pod
```

Output ke ahem hisse:

```
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
    Restart Count:  3
Events:
  Warning  BackOff  kubelet  Back-off restarting failed container crash-pod in pod crash-pod_default
```

Matlab: container is waqt `Waiting` hai, wajah `CrashLoopBackOff`. Pichli dafa wo `Error` se band hua, exit code 1. Girne ki asal wajah logs mein milegi.

Pichle (gire hue) container ke logs:

```bash
kubectl logs crash-pod --previous
```

Output:

```
crashing-now
```

`--previous` pichle container ke logs deta hai, jo troubleshooting mein sab se kaam ki cheez hai: jo container gir gaya, us ne marne se pehle kya kaha tha.

## Step 3 — restartPolicy: Never aur OnFailure (Dev Machine)

`never-fail.yaml` banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: never-fail
spec:
  restartPolicy: Never
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "echo main gir gaya; exit 2"]
```

```bash
kubectl apply -f never-fail.yaml
kubectl get pods
```

Output:

```
NAME         READY  STATUS  RESTARTS  AGE
never-fail   0/1    Error   0         10s
```

Matlab: container gira, RESTARTS 0 raha, Pod `Failed` phase mein ruk gaya. Dobara koshish nahi hui.

Ab `OnFailure` ke saath kamyab container:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: onfailure-ok
spec:
  restartPolicy: OnFailure
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "echo kaam ho gaya; exit 0"]
```

```bash
kubectl apply -f onfailure-ok.yaml
kubectl get pods
```

Output:

```
NAME           READY  STATUS     RESTARTS  AGE
onfailure-ok   0/1    Completed  0         8s
```

Matlab: exit code 0 matlab kamyabi, Pod `Completed` (phase `Succeeded`), restart ki zaroorat hi nahi pari. `OnFailure` sirf tab dobara chalata hai jab exit code 0 na ho.

## Step 4 — Host proof: worker node par exited containers (Worker Node)

Us worker node par jayein jahan crash-pod chal raha hai:

```bash
sudo crictl ps -a | grep crash-pod
```

Output mein kai rows aayengi, har restart ka ek purana `Exited` container, asal hex IDs ke saath. Matlab: har restart par naya container banta hai, purana exited para rehta hai. Pod ek hai, containers kai guzar chuke hain.

## Cleanup (Dev Machine)

```bash
kubectl delete pod crash-pod never-fail onfailure-ok
```

## Recap

- Phases paanch hain: Pending, Running, Succeeded, Failed, Unknown. STATUS phase nahi, container ki halat hai.
- `restartPolicy: Always` girne par dobara chalata hai, backoff 10 second se 5 minute tak barhta hai; yehi CrashLoopBackOff hai.
- `Never` kabhi restart nahi karta, `OnFailure` sirf fail hone par karta hai.
- Troubleshooting ki tartib: `kubectl get pods`, phir `kubectl describe pod` (exit code, events), phir `kubectl logs --previous`.
- Host par har restart ka purana container `crictl ps -a` mein Exited nazar aata hai.
