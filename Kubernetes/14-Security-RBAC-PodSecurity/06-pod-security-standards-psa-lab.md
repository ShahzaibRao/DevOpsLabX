# Pod Security Standards aur PSA Labels

## Concept
Pod Security Standards teen levels mein hain. Privileged matlab koi rok nahi. Baseline matlab woh mashhoor khatarnak cheezein band jo aam application ko chahiye hi nahi, jaise privileged container aur hostNetwork. Restricted sab se sakht hai, non-root user, saari capabilities drop, seccomp profile, ye sab lazmi.

Ye standards namespace par label laga kar enforce hote hain. pod-security.kubernetes.io/enforce label par level likh dein, phir us namespace mein jo Pod standard par poora nahi utarta woh bane ga hi nahi. Warn aur audit mode bhi hain, pehle warn par rakh kar dekho ke kya tootta hai, phir enforce karo. Yehi production ka sahi tareeqa hai.

## YAML
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: secure
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl apply -f ns.yaml
kubectl run privileged --image=nginx:alpine -n secure --overrides='{"spec":{"containers":[{"name":"p","image":"nginx:alpine","securityContext":{"privileged":true}}]}}'
kubectl run plain --image=nginx:alpine -n secure
```
Exact captured result: dono Pod reject hue, error mein exact violations aayi.

## Notes
Asal capture 2026-12-29: restricted namespace mein privileged aur plain dono reject, compliant Pod chala.
