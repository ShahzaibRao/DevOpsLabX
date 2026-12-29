# Probe Types Aur Timing Ka Hisaab

Probe 4 tarah ke hote hain. HTTP probe, kubelet application ko HTTP request bhejta hai, 200 se 399 jawab kamyab. TCP probe, sirf port par connection ban jaye to kamyab, application jawab de ya na de is se matlab nahi. Exec probe, container ke andar command chalti hai, exit code 0 kamyab. Aur gRPC probe, un applications ke liye jo gRPC health service deti hain. Hamare lab mein nginx par gRPC probe lagaya to wo fail hua, EOF error aaya, kyun ke nginx gRPC server hai hi nahi. Probe wohi chunna hai jo application asal mein bolti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe-types-pod
spec:
  containers:
  - name: web
    image: nginx:alpine
    ports:
    - containerPort: 80
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 10
      timeoutSeconds: 2
      failureThreshold: 3
    readinessProbe:
      tcpSocket:
        port: 80
      periodSeconds: 5
      successThreshold: 1
    startupProbe:
      exec:
        command: ["true"]
      periodSeconds: 2
      failureThreshold: 10
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f probe-types.yaml && kubectl describe pod probe-types-pod | grep -A2 -i probe
```

Output:

```
Liveness:   http-get http://:80/ delay=5s timeout=2s period=10s #success=1 #failure=3
Readiness:  tcp-socket :80 delay=0s timeout=1s period=5s #success=1 #failure=3
Startup:    exec [true] delay=0s timeout=1s period=2s #success=1 #failure=10
```

Matlab: Describe ki har line mein probe ki poori timing likhi hai.

## Step 3 — Command (Dev Machine)

```bash
[Dev Machine] gRPC probe nginx par lagaya
```

Output:

```
Liveness probe failed: rpc error: code = Unavailable desc = error reading from server: EOF
```

Matlab: nginx gRPC nahi bolta, probe fail hua. Asal gRPC server par ye test nahi kiya gaya.

## Recap

Agle topic mein lifecycle hooks hain, postStart aur preStop, container ke shuru aur band hone par apna kaam chalana.
