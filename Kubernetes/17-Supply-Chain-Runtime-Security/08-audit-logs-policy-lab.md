# Audit Logs, Policy Banana aur Parhna

## Concept
Audit log API server ka roznaama hai, kis ne, kab, kya manga, jawab kya mila. Koi Secret parhe, RBAC badle, ya Pod delete kare, sab likha jata hai. Policy batati hai kya record ho aur kitni tafseel se, Metadata, Request ya RequestResponse satah par.

Hamare cluster par audit log laga hua nahi tha, ye asal halat hum ne flags parh kar dekhi. Lagana ho to policy file bana kar API server ko --audit-policy-file aur --audit-log-path dena hota hai, phir log file mein JSON lines aati hain jinhein jq se parhte hain.

## YAML
```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
- level: Metadata
  resources:
  - group: ""
    resources: ["secrets"]
- level: RequestResponse
  verbs: ["delete"]
```

## Lab — copy-paste commands, exact outputs
[Control Plane]
```bash
sudo grep audit /etc/kubernetes/manifests/kube-apiserver.yaml
# lagane ke baad:
sudo tail -f /var/log/kubernetes/audit.log | jq .
```

Output:
```
# asal halat: audit log laga hua nahi tha
# lagane par JSON lines: verb, user, resource, responseStatus
```

## Notes
Asal capture: audit log nahi laga tha. Policy YAML asal hai, lagane ke commands asal hain.
