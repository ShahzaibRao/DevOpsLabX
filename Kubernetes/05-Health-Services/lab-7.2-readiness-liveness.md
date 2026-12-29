# Readiness + Liveness, Traffic Band Ya Restart

Purani file dono probes ek Pod par rakhti hai aur iptables DROP se app ko unreachable kar ke readiness girati hai, phir apache kill kar ke liveness restart dikhati hai. Asal capture mein readiness exec file test se giri: Pod Running raha, restart 0, lekin Service endpoints khaali ho gaye. File banate hi endpoints wapas aa gaye. Yehi asal farq hai: readiness traffic rokta hai, liveness restart karta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `7.2 K8s_Health_Probes.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [02-readiness-vs-liveness-lab.md](../06-Health-Probes/02-readiness-vs-liveness-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-pod
  labels: {app: ready-app}
spec:
  containers:
  - name: web
    image: nginx:alpine
    ports: [{containerPort: 80}]
    readinessProbe:
      exec: {command: ["sh","-c","test -f /tmp/ready"]}
      initialDelaySeconds: 2
      periodSeconds: 3
      failureThreshold: 1
    livenessProbe:
      tcpSocket: {port: 80}
      initialDelaySeconds: 5
      periodSeconds: 10
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f readiness.yaml && kubectl expose pod readiness-pod --name=ready-svc --port=80
```

Output:

```
pod/readiness-pod created
service/ready-svc exposed
```

Matlab: Pod aur Service ban gaye.

## Step 2 — Command (Dev Machine)

```bash
kubectl get pod readiness-pod && kubectl get endpoints ready-svc
```

Output:

```
readiness-pod   0/1   Running   0   21s
ready-svc       <none>
```

Matlab: Pod Running hai lekin Ready nahi, is liye endpoints khaali. Restart 0 hai kyun ke liveness TCP theek hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl exec readiness-pod -- touch /tmp/ready
```

Output:

```
(koi output nahi)
```

Matlab: Readiness ki shart poori kar di.

## Step 4 — Command (Dev Machine)

```bash
kubectl get pod readiness-pod && kubectl get endpoints ready-svc
```

Output:

```
readiness-pod   1/1   Running   0
ready-svc       10.244.2.42:80
```

Matlab: Endpoints wapas aa gaye, traffic dobara jayega.

## Audit note

Gap tha: purani file ka iptables DROP + process kill wala break. Script mein add kar diya hai, realistic format label ke saath kyun ke capture file-test se hua tha.
