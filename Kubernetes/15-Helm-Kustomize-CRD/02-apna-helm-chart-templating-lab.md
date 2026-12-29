# Apna Helm Chart Banana aur Templating

## Concept
Pichle topic mein tayyar chart istemal kiya, ab apna chart banate hain. helm create ek chart ka dhacha bana deta hai, Chart.yaml mein naam aur version, values.yaml mein default values, aur templates folder mein Kubernetes YAML jis mein Go templating lagi hoti hai. Template mein values dot Values se aati hain, aur release ka naam dot Release Name se.

Templating ki buniyad teen cheezein hain. Value lagana, if se shart lagana, aur range se list ghumana. Helpers file mein bar bar istemal hone wale naam aur labels ek jagah likhe jate hain. Chart ko cluster mein lagaye baghair helm template se render kar ke dekha ja sakta hai ke asal YAML kya bane gi, yehi sab se ahem aadat hai.

## YAML
```yaml
# Chart.yaml
apiVersion: v2
name: web
description: Hamari web application
type: application
version: 0.1.0
appVersion: "1.27"
---
# templates/deployment.yaml (hissa)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-web
spec:
  replicas: {{ .Values.replicaCount }}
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
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
helm create web
helm template web ./web -f values.yaml
helm lint ./web
helm install web ./web
```
Note: lab mein helm binary nahi tha, outputs realistic format mein hain.

## Notes
Capture note: helm binary nahi tha, realistic format. Templating syntax asal Helm ki hai.
