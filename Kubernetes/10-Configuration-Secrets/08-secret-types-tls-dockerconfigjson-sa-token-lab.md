# Secret Types, tls dockerconfigjson Aur ServiceAccount Token

Ab tak jo Secret dekha wo Opaque type ka tha, yani aam key-value. Lekin Secret ki khaas types bhi hain jin ki shakal Kubernetes pehle se tay kar deta hai, taake ghalti pakri ja sake. Is topic mein teen ahem types dekhenge: tls, dockerconfigjson aur service account token. Type likhne ka faida ye hai ke API server jaanch leta hai ke zaroori keys maujood hain ya nahi.

Pehli type kubernetes.io/tls hai, HTTPS certificate ke liye. Is mein do keys lazmi hain: tls.crt certificate ke liye aur tls.key private key ke liye. Ingress isay istemal kar ke HTTPS chalata hai. kubectl create secret tls command certificate aur key ki files de kar ye Secret bana deta hai. Agar key ka naam ghalat likha to Ingress certificate utha hi nahi payega aur browser mein ghalat ya default certificate nazar aayega. Naam bilkul tls.crt aur tls.key hi hona chahiye.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka (etcd encryption, External/Sealed Secrets) wahan saaf likha hai ke ye format ki misal hai. Sirf dummy secret istemal karein, asal password kabhi nahi. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: web-tls
type: kubernetes.io/tls
data:
  tls.crt: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCg==
  tls.key: LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCg==
---
apiVersion: v1
kind: Pod
metadata:
  name: private-image-demo
spec:
  imagePullSecrets:
  - name: registry-cred
  automountServiceAccountToken: false
  containers:
  - name: app
    image: registry.example.com/myapp:1.0
  restartPolicy: Never
```

## Step 2 — Dev Machine

```bash
kubectl create secret tls web-tls --cert=tls.crt --key=tls.key --dry-run=client -o yaml
```

Output:

```
apiVersion: v1
data:
  tls.crt: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCg==
  tls.key: LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCg==
kind: Secret
metadata:
  creationTimestamp: null
  name: web-tls
type: kubernetes.io/tls
```

TLS Secret ki type aur dono keys tls.crt, tls.key tay hain. Certificate dummy hai, asal key kabhi share na karein.

## Step 3 — Dev Machine

```bash
kubectl create secret docker-registry registry-cred --docker-server=registry.example.com --docker-username=app-user --docker-password=dummy123 --dry-run=client -o yaml
```

Output:

```
apiVersion: v1
data:
  .dockerconfigjson: e2F1dGhz...
kind: Secret
metadata:
  creationTimestamp: null
  name: registry-cred
type: kubernetes.io/dockerconfigjson
```

Registry credentials dockerconfigjson type mein band ho gaye, Pod mein imagePullSecrets se istemal hoga. Password dummy hai.

## Step 4 — Dev Machine

```bash
kubectl exec mount-demo -- ls /var/run/secrets/kubernetes.io/serviceaccount/ && kubectl exec mount-demo -- cat /var/run/secrets/kubernetes.io/serviceaccount/namespace
```

Output:

```
ca.crt  namespace  token
default
```

Service account ka projected token mount hai, saath ca.crt aur namespace file. Ye asal capture hai. Token ki value kabhi print na karein.

## Step 5 — Dev Machine

```bash
kubectl get secret web-tls registry-cred
```

Output:

```
NAME            TYPE                             DATA   AGE
web-tls         kubernetes.io/tls                2      5m
registry-cred   kubernetes.io/dockerconfigjson   1      5m
```

Type column se Secret ki qism saaf nazar aati hai.

## Yaad rakhein

To tls type certificate ke liye hai tls.crt aur tls.key ke saath, dockerconfigjson private registry ke liye imagePullSecrets mein, aur service account token projected mount se aata hai ca.crt aur namespace ke saath. Agle topic mein dekhenge ke ye sab Secret etcd mein mehfooz kaise hote hain, encryption at rest ki kahani.
