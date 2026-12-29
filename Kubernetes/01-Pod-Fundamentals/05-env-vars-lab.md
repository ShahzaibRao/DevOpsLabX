# Environment Variables aur Downward API

Container ko maloomat dene ka sab se aam tareeqa environment variables hain. YAML mein `env` ke neeche naam aur value likh dein, process ko wo value mil jati hai. Ek variable doosre variable se bhi ban sakta hai, `$(VAR)` likh kar. Aur downward API se Pod apni hi maloomat, jaise apna naam aur apna IP, environment variable mein le sakta hai.

Is lab mein hum teeno cheezein aur env badalne par aane wala asal error dekhenge.

> **Setup:** Saari commands Dev Machine par chalengi. Koi package install nahi karna para. Outputs asal cluster par perform kar ke liye gaye hain; Pod IP aap ke cluster par mukhtalif hoga.

## Step 1 — env-pod banayein (Dev Machine)

`env-pod.yaml` banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-pod
  labels:
    app: env-pod
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "env | grep -E 'GREETING|MESSAGE|POD_NAME|POD_IP'; sleep 3600"]
    env:
    - name: GREETING
      value: "hello"
    - name: MESSAGE
      value: "$(GREETING)-world"
    - name: POD_NAME
      valueFrom:
        fieldRef:
          fieldPath: metadata.name
    - name: POD_IP
      valueFrom:
        fieldRef:
          fieldPath: status.podIP
```

```bash
kubectl apply -f env-pod.yaml
kubectl logs env-pod
```

Output:

```
pod/env-pod created
GREETING=hello
MESSAGE=hello-world
POD_IP=10.244.2.7
POD_NAME=env-pod
```

Matlab:
- `MESSAGE` ne `$(GREETING)` se value uthai aur `hello-world` ban gaya. Dependent variable usi tartib mein likhna parta hai: pehle `GREETING`, phir us par mabni `MESSAGE`.
- `POD_NAME` aur `POD_IP` hum ne nahi likhe; downward API ne Pod ki apni maloomat utha kar de di. Application ko apna naam aur IP khud maloom ho gaya.

## Step 2 — Host proof: process ke environ mein dekhein (Dev Machine se, container ke andar)

Linux mein har process ki environment `/proc/1/environ` file mein hoti hai:

```bash
kubectl exec env-pod -- sh -c 'tr "\0" "\n" < /proc/1/environ | grep -E "GREETING|MESSAGE|POD_NAME|POD_IP"'
```

Output:

```
GREETING=hello
MESSAGE=hello-world
POD_IP=10.244.2.7
POD_NAME=env-pod
```

Matlab: jo YAML mein likha tha wahi asal mein process ke andar hai. Env koi Kubernetes ka jadoo nahi, Linux process ki asal environment hai.

## Step 3 — Tor kar dekhein: chalte Pod ka env badlein (Dev Machine)

```bash
kubectl set env pod/env-pod GREETING=changed
```

Output:

```
error: pods "env-pod" is forbidden: pod updates may not change fields other than `spec.containers[*].image`, `spec.initContainers[*].image`, `spec.activeDeadlineSeconds`, `spec.tolerations` (only additions to existing tolerations), `spec.terminationGracePeriodSeconds` (allow it to be set to 1 if it was previously negative)
```

Matlab: chalte hue Pod ka env nahi badal sakta. Pod ki spec taqreeban pathar par lakeer hai; sirf image aur chand khaas fields badal sakte hain. Env badalna hai to Pod dobara banana parega. Yehi wajah hai ke production mein Deployment istemal hota hai: wo purana Pod hata kar naya Pod naye env ke saath bana deta hai.

## Cleanup (Dev Machine)

```bash
kubectl delete pod env-pod
```

## Recap

- `env` se container process ko values milti hain, asal saboot `/proc/1/environ` mein hai.
- `$(VAR)` se ek variable doosre se banta hai, tartib ahem hai.
- Downward API (`fieldRef`) se Pod apna naam, IP aur node env mein le sakta hai.
- Chalte Pod ka env nahi badalta; naya Pod banana parta hai.
