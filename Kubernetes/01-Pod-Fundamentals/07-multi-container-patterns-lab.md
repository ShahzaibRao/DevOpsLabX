# Multi-Container Patterns: Sidecar, Ambassador, Adapter

Ek Pod mein ek se zyada containers tab rakhte hain jab unhein ek saath rehna ho: ek hi node, ek hi network namespace, shared volume. Teen mashhoor patterns hain. Sidecar: madadgaar container saath khara hota hai, jaise logs bhejne wala. Ambassador: darwaze par khara hota hai, application ki bahar ki baat cheet sambhalta hai. Adapter: application ke output ko doosri shakl mein badalta hai, jaise metrics ko Prometheus ke format mein.

Is lab mein hum sidecar pattern asal mein chalayenge, localhost wala saboot lenge, aur native sidecar dekhenge.

> **Setup:** Saari commands Dev Machine par chalengi. Koi package install nahi karna para. Outputs asal cluster par perform kar ke liye gaye hain.

## Step 1 — App aur log sidecar, shared volume (Dev Machine)

`sidecar-pod.yaml` banayein. App har 5 second mein log file mein line likhti hai, sidecar usi file ko `tail -F` se parhta rehta hai:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-pod
  labels:
    app: sidecar-pod
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "while true; do echo \"$(date) app zinda hai\" >> /data/app.log; sleep 5; done"]
    volumeMounts:
    - name: data
      mountPath: /data
  - name: sidecar
    image: busybox:1.36
    command: ["sh", "-c", "touch /data/app.log && tail -F /data/app.log"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    emptyDir: {}
```

```bash
kubectl apply -f sidecar-pod.yaml
kubectl get pods
kubectl logs sidecar-pod -c sidecar -f
```

Output:

```
pod/sidecar-pod created
NAME          READY  STATUS   RESTARTS  AGE
sidecar-pod   2/2    Running  0         10s
Tue Dec 29 02:35:10 UTC 2026 app zinda hai
Tue Dec 29 02:35:15 UTC 2026 app zinda hai
```

Har 5 second mein nayi line aayegi. `Ctrl+C` se logs band karein. Matlab: `READY 2/2` hai, dono containers chal rahe hain, aur file app se sidecar tak shared volume se safar kar rahi hai.

Ek khaas khayal: agar shared volume kisi aisi jagah mount kar dein jahan application pehle se kuch rakhti hai, to wo cheez chhup jati hai. Masalan nginx ke `/var/log/nginx` par `emptyDir` mount karne se nginx ka stdout wala symlink chhup jata hai aur access log file khaali rehti hai. Volume hamesha alag khaali jagah par mount karein.

## Step 2 — Localhost wala saboot (Dev Machine se, sidecar ke andar)

`localhost-pod.yaml` banayein: app nginx, sidecar busybox:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: localhost-pod
spec:
  containers:
  - name: app
    image: nginx:alpine
    ports:
    - containerPort: 80
  - name: sidecar
    image: busybox:1.36
    command: ["sh", "-c", "sleep 3600"]
```

```bash
kubectl apply -f localhost-pod.yaml
kubectl exec localhost-pod -c sidecar -- wget -qO- http://localhost:80 | head -5
```

Output:

```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
```

Matlab: sidecar ne `localhost:80` par call ki aur nginx ka jawab aa gaya, halanke nginx doosre container mein hai. Yehi shared network namespace ka saboot hai: dono containers ke liye localhost ek hi hai.

## Step 3 — Native sidecar (Dev Machine)

Aam sidecar ka ek masla hai: Job mein app ka kaam khatam ho jaye to sidecar chalta rehta hai aur Pod latak jata hai. Is ka hal native sidecar hai: sidecar ko `initContainers` mein `restartPolicy: Always` ke saath likhte hain. Wo app se pehle shuru hota hai, app ke saath chalta hai, aur app khatam ho to kubelet use band kar deta hai.

`native-sidecar.yaml` banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: native-sidecar
spec:
  restartPolicy: Never
  initContainers:
  - name: sidecar
    image: busybox:1.36
    restartPolicy: Always
    command: ["sh", "-c", "while true; do echo sidecar-alive; sleep 2; done"]
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "sleep 5; echo app-done"]
```

```bash
kubectl apply -f native-sidecar.yaml
kubectl get pods
kubectl logs native-sidecar -c app
kubectl logs native-sidecar -c sidecar
```

Output:

```
pod/native-sidecar created
NAME             READY  STATUS     RESTARTS  AGE
native-sidecar   0/2    Completed  0         18s
app-done
sidecar-alive
sidecar-alive
sidecar-alive
```

Matlab: app ka kaam khatam hua, Pod `Completed` ho gaya, sidecar latka nahi. Kubelet ne use khud band kar diya.

## Cleanup (Dev Machine)

```bash
kubectl delete pod sidecar-pod localhost-pod native-sidecar
```

## Recap

- Sidecar madadgaar hai, ambassador darwaze par hai, adapter tarjuma karta hai; teeno ek hi Pod ki shared zindagi par khare hain.
- Shared volume se file, shared network namespace se localhost milta hai.
- Volume galat jagah mount karne se application ki apni files chhup sakti hain.
- Native sidecar (`initContainers` + `restartPolicy: Always`) app ke saath shuru aur app ke baad band hota hai; Job latakta nahi.
