# Liveness Probe, App Tor Kar Auto-Restart Dekho

Purani file ka lab ye tha: web Pod chalao, andar index file delete karo, liveness probe fail ho aur container khud restart ho jaye. Asal capture mein yehi kaam ghalat health path `/healthz-missing` se kiya gaya, 404 aaya, kubelet ne container restart kiya. Dono ka matlab ek hai: process zinda hona kaafi nahi, app ka jawab dena zaroori hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `7.1 Kubernetes_Liveness_Probes.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [01-liveness-probe-lab.md](../06-Health-Probes/01-liveness-probe-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-pod
  labels: {app: liveness}
spec:
  containers:
  - name: web
    image: nginx:alpine
    ports: [{containerPort: 80}]
    livenessProbe:
      httpGet: {path: /healthz-missing, port: 80}
      initialDelaySeconds: 3
      periodSeconds: 5
      timeoutSeconds: 2
      failureThreshold: 2
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f liveness.yaml
```

Output:

```
pod/liveness-pod created
```

Matlab: Probe jaan kar ghalat path par hai taake failure asal mein nazar aaye. Purani file wala tareeqa chaho to sahi path `/` rakho aur phir `kubectl exec liveness-pod -- rm /usr/share/nginx/html/index.html` kar do, nateeja wohi hoga.

## Step 2 — Command (Dev Machine)

```bash
kubectl get pods -w
```

Output:

```
liveness-pod   1/1   Running   1 (4s ago)   21s
```

Matlab: RESTARTS barh gaya. Asal capture mein 2 minute par restarts 3 ho gaye thay.

## Step 3 — Command (Dev Machine)

```bash
kubectl describe pod liveness-pod
```

Output:

```
Liveness: http-get http://:80/healthz-missing delay=3s timeout=2s period=5s #success=1 #failure=2
Warning  Unhealthy  kubelet  Liveness probe failed: HTTP probe failed with statuscode: 404
Normal   Killing    kubelet  Container web failed liveness probe, will be restarted
```

Matlab: Event saaf batata hai kis ne, kyun restart kiya: kubelet ne, probe fail honay par.

## Step 4 — Command (Dev Machine)

```bash
kubectl delete pod liveness-pod
```

Output:

```
pod "liveness-pod" deleted
```

Matlab: Cleanup.

## Audit note

Cover hai. Purani file ka index-delete wala break script mein add kar diya hai.
