# Helm Install, Upgrade, Rollback aur Values

## Concept
Is chapter mein YAML sambhalne ke tareeqe seekhenge. Pehle Helm. Masla ye hai ke ek application ke Deployment, Service, ConfigMap aur Ingress, har environment ke liye alag values ke saath chahiye hote hain. Copy paste kar ke badalna ghaltiyon ka ghar hai. Helm chart ek package hai jis mein templates aur default values hoti hain, aur release woh asal installation hai jo cluster mein chal rahi hai.

Helm install chart ko values ke saath render kar ke Kubernetes objects bana deta hai. Upgrade nayi values ya naya chart version lagata hai aur revision number barh jata hai. Kuch garbar ho jaye to rollback pichli revision par wapas le jata hai. History mein har revision ka record rehta hai. Ye bilkul Deployment ke rollout jaisa hai lekin poori application ke liye.

## YAML
```yaml
# values.yaml
replicaCount: 2
image:
  repository: nginx
  tag: "1.27-alpine"
service:
  type: ClusterIP
  port: 80
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install web bitnami/nginx -f values.yaml
helm list
helm upgrade web bitnami/nginx -f values.yaml --set replicaCount=3
helm history web
helm rollback web 1
```
Note: lab mein helm binary nahi tha, outputs realistic format mein hain, asal capture nahi.

## Notes
Capture note: helm binary lab mein maujood nahi tha. Commands asal Helm commands hain, outputs realistic format, capture ka dawa nahi.
