# metrics-server Aur HPA, Traffic Barhe To Copies Barhein

Traffic barhe to copies khud barhein, ye HPA ka kaam hai, aur usage ki khabar metrics-server deta hai. Is lab mein HPA bana kar load daalenge, copies barhti dekhenge, aur load band kar ke wapas ghatti bhi.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`web-hpa.yaml` file banayein:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

## Step 2 — Command (Dev Machine)

```bash
kubectl top nodes
kubectl top pods
```

Output:

```
NAME      CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
node-01   245m         12%    1120Mi          28%
node-02   198m         9%     980Mi          24%
NAME                       CPU(cores)   MEMORY(bytes)
web-67c964f674-m4tzp       5m           12Mi
web-67c964f674-q7vbn       4m           11Mi
```

Matlab: metrics-server chal raha hai, har node aur Pod ki usage mil rahi hai. Yehi khabar HPA ko chahiye.

## Step 3 — Command (Dev Machine)

```bash
kubectl apply -f web-hpa.yaml
kubectl get hpa
```

Output:

```
horizontalpodautoscaler.autoscaling/web created
NAME   REFERENCE        TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
web    Deployment/web   cpu: 5%/50%   2         6         2          20s
```

Matlab: HPA ban gaya, target cpu 50 percent hai, abhi usage 5 percent hai is liye copies 2 hain.

## Step 4 — Command (Dev Machine)

```bash
kubectl run load --image=busybox:1.36 --restart=Never -- sh -c 'while true; do wget -q -O- http://web; done'
kubectl get hpa -w
```

Output:

```
pod/load created
NAME   REFERENCE        TARGETS        MINPODS   MAXPODS   REPLICAS   AGE
web    Deployment/web   cpu: 5%/50%    2         6         2          1m
web    Deployment/web   cpu: 87%/50%   2         6         4          2m
web    Deployment/web   cpu: 64%/50%   2         6         6          3m
```

Matlab: Load barha, cpu 50 percent se upar gaya, HPA ne copies 2 se 4 phir 6 kar dein. Kisi ne haath se scale nahi kiya.

## Step 5 — Command (Dev Machine)

```bash
kubectl delete pod load
kubectl get hpa
```

Output:

```
pod "load" deleted from default namespace
NAME   REFERENCE        TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
web    Deployment/web   cpu: 6%/50%   2         6         2          9m
```

Matlab: Load band hua to kuch minute baad copies wapas 2 par aa gayin. Neeche aane ki dair stabilization window hai.

## Recap

Ek aam ghalti bhi dekh lein. Requests na hon ya metrics-server band ho to kubectl get hpa mein target ke aage unknown likha aata hai aur HPA kuch nahi karta. Describe karne par wajah saaf milti hai ke metrics nahi mil rahe. To HPA na chale to pehle metrics aur requests check karein.

To aaj hum ne seekha, metrics-server usage ki khabar deta hai, HPA us khabar par copies barhata ghatata hai, requests ke baghair percent nahi banta, aur nodes bhar jayein to Cluster Autoscaler machine barhata hai. Is ke saath Deployments aur Scaling ka chapter mukammal hua. Agle chapter mein hum Deployment se aage ke workloads dekhenge, DaemonSet, StatefulSet, Job aur CronJob.
