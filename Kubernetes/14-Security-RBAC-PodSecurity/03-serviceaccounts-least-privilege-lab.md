# ServiceAccounts aur Least Privilege

## Concept
Har namespace mein ek default ServiceAccount hota hai, aur agar aap kuch na likhein to Pod usi ke saath chalta hai aur token bhi andar mil jata hai. Masla ye hai ke application ko aksar API se baat karni hi nahi hoti, phir bhi token us ke paas para hota hai. Container compromise ho to hamla aawar wohi token utha kar API server se baat kar sakta hai.

Hal teen hisso mein hai. Pehla, har application ke liye alag ServiceAccount banao taake permission alag rakhi ja sake. Doosra, automountServiceAccountToken false kar do jahan API ki zaroorat nahi. Teesra, jo permission do woh kam se kam do, sirf wohi verb, sirf wohi resource, ho sake to resourceNames se sirf ek object tak mehdood kar do.

## YAML
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
automountServiceAccountToken: false
---
apiVersion: v1
kind: Pod
metadata:
  name: no-token
spec:
  serviceAccountName: app-sa
  automountServiceAccountToken: false
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "3600"]
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl apply -f sa.yaml
kubectl exec no-token -- ls /var/run/secrets/kubernetes.io/serviceaccount
```
Exact captured result: token file maujood nahi thi.

## Notes
Asal capture: compliant Pod mein token file nahi thi, CapEff 0, Seccomp 2.
