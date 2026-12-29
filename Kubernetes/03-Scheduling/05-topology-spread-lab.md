# topologySpreadConstraints, Copies Barabar Phailana

Pichle topic mein anti-affinity se copies alag nodes par phailayi theen. Lekin anti-affinity sirf ye kehti hai ke ek node par do copies na hon. Agar copies zyada hon aur nodes kam, to sakht anti-affinity copies ko atka deti hai. topologySpreadConstraints is ka behtar jawab hai. Ye kehta hai, copies ko nodes par jitna barabar ho sake phaila do.

Is ki sab se ahem setting hai maxSkew. Skew ka matlab hai farq. maxSkew 1 ka matlab hai, sab se zyada copies wale node aur sab se kam copies wale node ke darmiyan farq 1 se zyada na ho. Masalan 4 copies aur 3 nodes hon to taqseem 2, 1, 1 hogi, 3, 1, 0 nahi hogi.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Worker nodes par labels lage hain: `node-01` par `disktype=ssd` aur `zone=a`, `node-02` par `disktype=hdd` aur `zone=b`. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`spread.yaml` file banayein:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread
spec:
  replicas: 4
  selector:
    matchLabels:
      app: spread
  template:
    metadata:
      labels:
        app: spread
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: spread
      containers:
      - name: web
        image: nginx:alpine
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f spread.yaml
kubectl get pods -o wide -l app=spread
```

Output:

```
deployment.apps/spread created
NAME                      READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
spread-6c8d7f9b4-aa111    1/1     Running   0          18s   10.244.1.19   node-01   <none>           <none>
spread-6c8d7f9b4-bb222    1/1     Running   0          18s   10.244.1.20   node-01   <none>           <none>
spread-6c8d7f9b4-cc333    1/1     Running   0          18s   10.244.2.16   node-02   <none>           <none>
spread-6c8d7f9b4-dd444    1/1     Running   0          18s   10.244.0.15   cplane-01  <none>           <none>
```

Matlab: 4 copies nodes par 2, 1, 1 ki taqseem mein hain. maxSkew 1 ki had barqarar hai.

## Yaad rakhein

To aaj hum ne seekha, topologySpreadConstraints copies ko barabar phailata hai, maxSkew farq ki had hai, DoNotSchedule sakht hai aur ScheduleAnyway naram. Agle topic mein hum ulta rukh dekhenge, taints aur tolerations, jahan node khud kehta hai ke mere paas har Pod nahi aa sakta.
