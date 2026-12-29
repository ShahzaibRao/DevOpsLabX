# Production-Ready Deployment, Sirf Image Se Kaam Nahi Chalta

Sirf image aur replicas wala Deployment production mein nahi chalta. Resources, probes, strategy, history aur labels, har hisay ki ek wajah hai. Is lab mein mukammal production-ready Deployment bana kar har hisa describe output mein dekhenge aur probe tor kar us ka kaam sabit karenge.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`web-production.yaml` file banayein:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
    tier: frontend
    team: platform
spec:
  replicas: 3
  revisionHistoryLimit: 5
  minReadySeconds: 5
  progressDeadlineSeconds: 300
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
        version: v1
        tier: frontend
    spec:
      containers:
      - name: web
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 250m
            memory: 256Mi
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 2
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f web-production.yaml
kubectl get deployments
kubectl describe deployment web | head -40
```

Output:

```
deployment.apps/web created
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    3/3     3            3           30s
Name:                   web
Namespace:              default
Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        5
RollingUpdateStrategy:  1 max unavailable, 1 max surge
Pod Template:
  Labels:  app=web
           tier=frontend
           version=v1
  Containers:
   web:
    Image:      nginx:1.27-alpine
    Port:       80/TCP
    Limits:
      cpu:     250m
      memory:  256Mi
    Requests:
      cpu:        100m
      memory:     128Mi
    Liveness:     http-get http://:80/ delay=10s timeout=1s period=10s
    Readiness:    http-get http://:80/ delay=2s timeout=1s period=5s
```

Matlab: Describe Deployment ka pura record hai: replicas, strategy, resources aur probes sab nazar aa rahe hain.

## Step 3 — Command (Dev Machine)

```bash
kubectl patch deployment web -p '{"spec":{"template":{"spec":{"containers":[{"name":"web","readinessProbe":{"httpGet":{"path":"/galat","port":80}}}]}}}}'
kubectl get pods
```

Output:

```
deployment.apps/web patched
NAME                       READY   STATUS    RESTARTS   AGE
web-7d9f8c6b5-x1abc       0/1     Running   0          20s
web-67c964f674-m4tzp       1/1     Running   0          3m
web-67c964f674-q7vbn       1/1     Running   0          3m
```

Matlab: Probe ka path ghalat ho to naya Pod Running hai lekin Ready 0/1 hai, traffic usay nahi milega. Yehi probe ki hifazat hai.

## Recap

Ab isay tor kar dekhte hain. Readiness probe ka path ghalat kar dein to Pod Running to hoga lekin Ready 0/1 rahega, aur Deployment ki ready gintee poori nahi hogi. Yehi probe ka kaam hai, kharab Pod ko traffic se door rakhna. Probe theek karte hi Pod Ready ho jata hai.

To production-ready ka matlab hai, resources taake Pod dabao mein pehle na mare, probes taake tayyar hone se pehle traffic na mile, strategy aur history taake update mehfooz ho, aur labels taake har cheez pehchani ja sake. Agle topic mein hum update wale hisay ko kholenge, rolling update asal mein kaise kaam karta hai.
