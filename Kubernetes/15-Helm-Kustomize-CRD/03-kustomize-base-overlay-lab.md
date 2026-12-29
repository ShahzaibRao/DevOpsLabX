# Kustomize Base, Overlay, Patches aur Generators

## Concept
Kustomize doosra tareeqa hai. Yahan templating nahi hoti, asal YAML hi likhi jati hai. Base mein woh cheezein jo har environment mein ek jaisi hain. Overlay mein sirf farq, jaise dev mein replicas 3 aur image tag doosra. kubectl ke andar kustomize built in aata hai, alag binary ki zaroorat nahi, aur yehi hum ne asal perform kiya.

Lab mein base mein Deployment tha, overlay ne naam ke aage dev lagaya, replicas 3 kiye aur image tag badla. kubectl kustomize chalaya to rendered YAML saamne aayi, naam dev-web, replicas 3, naya tag. Phir kubectl apply minus k se wohi rendered cheez cluster mein lag jati hai. Jo dikha wohi laga, darmiyan mein koi jaadu nahi.

## YAML
```yaml
# base/kustomization.yaml
resources:
- deployment.yaml
---
# base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.27-alpine
---
# overlays/dev/kustomization.yaml
resources:
- ../../base
namePrefix: dev-
replicas:
- name: web
  count: 3
images:
- name: nginx
  newTag: 1.28-alpine
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl kustomize overlays/dev
kubectl apply -k overlays/dev
```
Exact captured result: rendered YAML mein naam dev-web, replicas 3, image tag badla hua aaya.

## Notes
Asal capture 2026-12-29: kubectl kustomize base/overlay, dev-web, replicas 3, image tag badla, rendered YAML dekhi.
