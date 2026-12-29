# Prometheus, Grafana aur Logging Pipeline Intro

## Concept
Troubleshooting ka aakhri hissa hai pehle se dekhna. Prometheus metrics jama karta hai, har Pod aur node se, aur Grafana un ke dashboard banata hai. Alert tab lagta hai jab error rate ya memory had cross kare, user ke shikayat karne se pehle.

Logging pipeline mein har node se logs jama ho kar ek jagah aate hain, taake Pod marne ke baad bhi us ke logs milen. kubectl logs sirf zinda Pod tak hai, pipeline us se aage hai.

## YAML
```yaml
# Prometheus Helm se lagta hai:
# helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
helm install monitoring prometheus-community/kube-prometheus-stack
kubectl get pods -n monitoring
kubectl top pods
kubectl top nodes
```

Output:
```
# realistic format, is cluster ka capture nahi:
# monitoring-prometheus-0   2/2   Running
# kubectl top asal mein chala, metrics-server maujood tha
```

## Notes
Saaf note: Prometheus/Grafana is cluster mein nahi thay, metrics-server tha aur kubectl top asal chala.
