# Immutable Runtime Containers

## Concept
Aakhri usool ye hai ke chalta container badla na ja sake. readOnlyRootFilesystem true kar do to container apni filesystem mein kuch likh hi nahi sakta, hamla-awar file gira bhi de to jagah nahi milti. Jahan likhna zaroori ho wahan alag emptyDir volume do, had ke andar.

Hamare cluster par readOnly root filesystem ka saboot asal mein liya gaya, likhne ki koshish par error aaya. Saath runAsNonRoot, capabilities drop ALL aur seccomp profile, ye sab mil kar container ko band dabba bana dete hain, jo kaam ke liye hai bas wahi kare.

## YAML
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: locked
spec:
  containers:
  - name: app
    image: nginx:alpine
    securityContext:
      readOnlyRootFilesystem: true
      runAsNonRoot: true
      runAsUser: 101
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: tmp
    emptyDir: {}
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl apply -f locked.yaml
kubectl exec locked -- touch /hack
kubectl exec locked -- touch /tmp/ok && echo likha-gaya
```

Output:
```
touch: /hack: Read-only file system
likha-gaya
```

## Notes
Asal capture: readOnlyRootFilesystem par likhne ka error saboot ke tor par mila.
