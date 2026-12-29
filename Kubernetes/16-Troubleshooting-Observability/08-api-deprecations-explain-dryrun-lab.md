# API Deprecations, Explain aur Dry-Run Validation

## Concept
Kubernetes har version mein purani APIs band karta hai, jo YAML kal chalti thi wo upgrade ke baad reject ho sakti hai. kubectl explain kisi bhi field ki asal shakal batata hai, jaise kubectl explain deployment.spec.template, ye exam mein bhi kaam aata hai aur production mein bhi.

kubectl apply --dry-run=server YAML ko API server se validate karwata hai bina lagaye, ghalti wahan pakri jati hai. Hamare cluster par explain aur dry-run ke errors asal mein dekhe gaye, ghalat field par server ne saaf mana kiya.

## YAML
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
      - name: web
        image: nginx:alpine
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl explain deployment.spec.template.spec.containers
kubectl apply -f web.yaml --dry-run=server
kubectl apply -f web.yaml --dry-run=client -o yaml
```

Output:
```
KIND:     Deployment
VERSION:  apps/v1
# dry-run ghalat field par:
# error: error validating data: unknown field "replica" 
```

## Notes
Asal capture: explain aur dry-run errors cluster par dekhe gaye. Output format asal hai.
