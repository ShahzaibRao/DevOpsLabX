# seccomp, AppArmor, sysctls aur fsGroup

## Concept
seccomp kernel ke system calls par pabandi hai. Container jo system call kar hi nahi sakta, hamla aawar usay istemal bhi nahi kar sakta. RuntimeDefault profile aam applications ke liye mehfooz default hai. Lab mein compliant Pod ka Seccomp mode 2 aaya, matlab filter mode on hai. Localhost profile se apni custom profile bhi di ja sakti hai jo node par rakhi hoti hai.

AppArmor usi soch ki doosri shakal hai, file aur network access par profile based pabandi. securityContext mein appArmorProfile diya ja sakta hai, RuntimeDefault ya Localhost. Dono ka maqsad ek hai, container ko sirf utni taqat do jitni kaam ke liye chahiye.

## YAML
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardened
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
    sysctls:
    - name: net.core.somaxconn
      value: "1024"
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "3600"]
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
      appArmorProfile:
        type: RuntimeDefault
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl apply -f hardened.yaml
kubectl exec hardened -- grep Seccomp /proc/1/status
```
Exact captured output: Seccomp 2.

## Notes
Asal capture: Seccomp mode 2 compliant Pod mein. AppArmor node par supported hona chahiye, apne cluster par verify karein.
