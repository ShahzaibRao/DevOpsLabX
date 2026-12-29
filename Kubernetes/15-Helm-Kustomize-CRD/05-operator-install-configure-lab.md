# Operator Install aur Configure Karna

## Concept
Operator woh controller hai jo custom resource ko parh kar asal kaam karta hai, aur woh kaam jo ek tajurba kaar insaan haath se karta. Database ka operator backup leta hai, failover karta hai, version upgrade karta hai. Aap sirf custom resource mein likhte hain ke mujhe 3 node ka database chahiye, baaki sambhalna operator ka kaam hai.

Operator lagane ka tareeqa aam tor par ye hai, pehle CRD lagti hai, phir controller ka Deployment, us ki RBAC permission, aur phir aap custom resource banate hain. Controller watch lagata hai, har tabdeeli par reconcile loop chalata hai, asal halat ko matlooba halat ke barabar karne ki koshish karta hai. Yehi loop Kubernetes ke har controller ka dil hai.

## YAML
```yaml
# Operator ka aam dhacha
# 1. CRD
# 2. Controller Deployment + ServiceAccount + RBAC
# 3. Custom Resource (aap ki matlooba halat)
apiVersion: example.com/v1
kind: Widget
metadata:
  name: mera-widget
spec:
  size: 3
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl get crd
kubectl get pods -n operator-system
kubectl get widgets
kubectl describe widget mera-widget
```
Note: lab mein operator installed nahi tha, ye commands tareeqa dikhane ke liye hain.

## Notes
Capture note: operators none in lab. Koi khaas operator capture ka dawa nahi.
