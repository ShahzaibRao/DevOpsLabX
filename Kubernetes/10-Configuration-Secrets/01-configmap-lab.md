# ConfigMap, Configuration Image Se Bahar

Is chapter mein Configuration aur Secrets samjhenge, yani application ki settings aur hassas maloomat ko container image se bahar rakhna. Pehla topic ConfigMap hai. Sochiye ek hi image development, staging aur production mein chalti hai, lekin database ka address, log level aur feature flag har jagah mukhtalif hai. Agar ye values image ke andar band kar dein to har environment ke liye nayi image banani pare gi, aur ek chhoti si setting badalne par poora build aur deploy dobara hoga. ConfigMap is maslay ka hal hai: ghair-hassas configuration ek alag Kubernetes object mein rakho, Pod usay parh le, image wahi rahe.

ConfigMap ke andar data hota hai, key aur value ke joray. Value saada string bhi ho sakti hai aur poori file bhi, masalan nginx.conf ya application.properties ka pura content ek key ke neeche. Banane ke teen tareeqay hain: YAML likh kar, kubectl create configmap --from-literal se, aur --from-file se jahan file ka naam key ban jata hai aur content value. Binary data ke liye binaryData field hai, lekin aam tor par ConfigMap text configuration ke liye hai. Ek hadd yaad rakhein, ConfigMap ka size 1 MiB se zyada nahi ho sakta, kyun ke ye etcd mein store hota hai aur etcd bari files ke liye nahi bana.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka (etcd encryption, External/Sealed Secrets) wahan saaf likha hai ke ye format ki misal hai. Sirf dummy secret istemal karein, asal password kabhi nahi. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_MODE: "production"
  LOG_LEVEL: "info"
  app.properties: |
    server.port=8080
    feature.new-ui=true
---
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","echo APP_MODE=$APP_MODE LOG_LEVEL=$LOG_LEVEL; sleep 3600"]
    envFrom:
    - configMapRef:
        name: app-config
  restartPolicy: Never
```

## Step 2 — Dev Machine

```bash
kubectl apply -f configmap.yaml && kubectl get configmap app-config -o yaml
```

Output:

```
configmap/app-config created
pod/config-demo created
apiVersion: v1
data:
  APP_MODE: production
  LOG_LEVEL: info
  app.properties: |
    server.port=8080
    feature.new-ui=true
kind: ConfigMap
metadata:
  name: app-config
```

ConfigMap ban gaya, data key-value ki shakal mein mehfooz hai, poori file bhi ek key hai.

## Step 3 — Dev Machine

```bash
kubectl logs config-demo
```

Output:

```
APP_MODE=production LOG_LEVEL=info
```

Pod ne envFrom se ConfigMap ki values environment mein utha lein.

## Step 4 — Dev Machine

```bash
kubectl create configmap from-literal-demo --from-literal=COLOR=blue --dry-run=client -o yaml
```

Output:

```
apiVersion: v1
data:
  COLOR: blue
kind: ConfigMap
metadata:
  creationTimestamp: null
  name: from-literal-demo
```

--from-literal se bhi ConfigMap banta hai, --dry-run=client -o yaml se pehle YAML dekh sakte hain.

## Step 5 — Dev Machine

```bash
kubectl describe pod broken-config | grep -A2 Events
```

Output:

```
  Warning  Failed  kubelet  Error: couldn't find key MISSING_KEY in ConfigMap default/app-config
```

Ghalat key maangne par Pod CreateContainerConfigError mein rukta hai, wajah events mein saaf hai. (Output format ki misal hai, asal wajah yehi aati hai.)

## Yaad rakhein

To ConfigMap ghair-hassas configuration ko image se alag rakhta hai, key-value ya poori file, environment variable ya mount ke zariye Pod tak pohanchta hai. Agle topic mein Secret dekhenge, aur ye bhi ke base64 encryption kyun nahi hai.
