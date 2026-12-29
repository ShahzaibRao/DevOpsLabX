# securityContext Poora, runAsNonRoot, Capabilities, readOnlyRootFS

## Concept
securityContext woh jagah hai jahan container ki asal taqat tay hoti hai. runAsNonRoot true ka matlab container root user se nahi chalega, aur runAsUser se exact user ID di ja sakti hai. allowPrivilegeEscalation false karne se process setuid ke zariye taqat nahi barha sakta. readOnlyRootFilesystem true karne se container apni filesystem par likh hi nahi sakta, likhne ki jagah sirf woh volume hai jo aap dein.

Capabilities Linux kernel ki taqat ke chhote chhote hisse hain. Default mein container ko kuch capabilities milti hain. Restricted tareeqa ye hai ke drop ALL kar do, phir jo chahiye sirf wohi add karo, aam tor par sirf NET_BIND_SERVICE agar 1024 se neeche port chahiye. Lab mein compliant Pod ke andar CapEff zero aaya, yani effective capabilities koi nahi.

## YAML
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: compliant
  namespace: secure
spec:
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "3600"]
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl apply -f compliant.yaml
kubectl exec -n secure compliant -- id
kubectl exec -n secure compliant -- grep -E 'CapEff|Seccomp' /proc/1/status
```
Exact captured outputs: uid 10001, CapEff 0, Seccomp 2, token file nahi thi.

## Notes
Asal capture: uid10001, CapEff0, Seccomp2, read-only rootfs, token file nahi.
