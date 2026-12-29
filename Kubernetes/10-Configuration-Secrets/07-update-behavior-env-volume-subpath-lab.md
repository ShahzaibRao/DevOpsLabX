# Update Behavior, env vs volume vs subPath

Pichle topic ke aakhir mein woh hadsa suna tha jahan ConfigMap badla lekin Pods purani value par chalte rahe. Is topic mein is ka asal sach teen hison mein dekhenge: environment variable, volume mount aur subPath. Teeno ka update behavior mukhtalif hai, aur ye farq na samajhna production ki sab se aam configuration ghalti hai.

Pehla: environment variable kabhi update nahi hota. Wajah system level ki hai. Environment variable process start hotay waqt us ke memory mein tay ho jata hai, baad mein bahar se koi usay badal nahi sakta. ConfigMap badal dein, Secret badal dein, chalta hua container purani value hi dekhe ga. Nayi value chahiye to Pod restart karna pare ga, yani naya process banana pare ga. Perform kar ke yehi dekha: ConfigMap badla, container ke andar environment waisa ka waisa raha.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka (etcd encryption, External/Sealed Secrets) wahan saaf likha hai ke ye format ki misal hai. Sirf dummy secret istemal karein, asal password kabhi nahi. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: update-demo
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","sleep 3600"]
    env:
    - name: APP_MODE
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_MODE
    volumeMounts:
    - name: config
      mountPath: /etc/app-config
      readOnly: true
    - name: config-file
      mountPath: /etc/single/app.properties
      subPath: app.properties
      readOnly: true
  volumes:
  - name: config
    configMap:
      name: app-config
  - name: config-file
    configMap:
      name: app-config
  restartPolicy: Never
```

## Step 2 — Dev Machine

```bash
kubectl exec update-demo -- sh -c 'echo env=$APP_MODE; cat /etc/app-config/APP_MODE; cat /etc/single/app.properties'
```

Output:

```
env=production
production
server.port=8080
feature.new-ui=true
```

Shuru mein teeno jagah ek hi configuration hai.

## Step 3 — Dev Machine

```bash
kubectl patch configmap app-config --type merge -p '{"data":{"APP_MODE":"staging"}}'
```

Output:

```
configmap/app-config patched
```

ConfigMap ki value production se staging kar di.

## Step 4 — Dev Machine

```bash
kubectl exec update-demo -- sh -c 'echo env=$APP_MODE; cat /etc/app-config/APP_MODE'
```

Output:

```
env=production
production
```

Foran check karne par dono purane hain, volume ko waqt lagta hai. Ye asal capture ka behavior hai.

## Step 5 — Dev Machine

```bash
sleep 90; kubectl exec update-demo -- sh -c 'echo env=$APP_MODE; cat /etc/app-config/APP_MODE; ls -l /etc/app-config/..data'
```

Output:

```
env=production
staging
lrwxrwxrwx    1 root     root            31 Dec 29 08:02 ..data -> ..2026_12_29_08_02_00.123456789
```

Takreeban 1 se 2 minute baad volume file staging ho gayi aur ..data symlink naye folder ki taraf mur gaya, lekin environment ab bhi production hai. Ye asal capture hai, timestamp format ki misal hai.

## Step 6 — Dev Machine

```bash
kubectl exec update-demo -- cat /etc/single/app.properties
```

Output:

```
server.port=8080
feature.new-ui=true
```

subPath wali file kabhi update nahi hoti, ConfigMap badalne ke baad bhi purani rehti hai. Ye asal capture hai.

## Yaad rakhein

Yaad rakhein: environment kabhi nahi badalta, volume mount 1 se 2 minute mein ..data symlink se badal jata hai, subPath kabhi nahi badalta. Agle topic mein Secret ki khaas types dekhenge: tls, dockerconfigjson aur service account token.
