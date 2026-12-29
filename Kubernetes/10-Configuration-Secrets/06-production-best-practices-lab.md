# Production Best Practices, Configuration Ki Hifazat

Ab tak ConfigMap, Secret, mount, stringData aur immutable dekh liye. Is topic mein production ke usool ek jagah jama karte hain, kyun ke configuration ki ghaltiyan aksar code ki ghaltiyon se zyada mehngi parti hain. Pehla usool: configuration image se bahar, lekin har environment ki configuration alag aur saaf naam ke saath. Ek hi image har jagah, farq sirf ConfigMap aur Secret ka. Agar production ki value development wali file mein ghus gayi to samjhein hadsa tay hai.

Doosra usool: Secret kabhi Git mein nahi, na base64 mein na stringData mein. Git mein sirf ishaara rakhein ke secret kahan se aayega, asal value bahar ke system se aaye, jis ki tafseel aakhri topic mein hai. Teesra usool: kam se kam access. RBAC mein Secret parhne ki ijazat sirf unhi ko dein jinhein waqai chahiye, aur yaad rakhein ke jis Pod ko Secret mount hai, us Pod mein exec karne wala bhi secret parh sakta hai. Is liye production Pods mein exec ki ijazat bhi mehdood rakhein.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka (etcd encryption, External/Sealed Secrets) wahan saaf likha hai ke ye format ki misal hai. Sirf dummy secret istemal karein, asal password kabhi nahi. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config-v2
immutable: true
data:
  APP_MODE: "production"
  LOG_LEVEL: "info"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:1.27-alpine
        volumeMounts:
        - name: config
          mountPath: /etc/app-config
          readOnly: true
        - name: secret
          mountPath: /etc/app-secret
          readOnly: true
      volumes:
      - name: config
        configMap:
          name: app-config-v2
      - name: secret
        secret:
          secretName: app-secret-v1
          defaultMode: 0400
```

## Step 2 — Dev Machine

```bash
kubectl auth can-i get secrets --as=system:serviceaccount:default:default
```

Output:

```
no
```

Default service account ko Secret parhne ki ijazat nahi honi chahiye, kam se kam access ka usool. (Jawab cluster ki RBAC par munhasir hai, format ki misal hai.)

## Step 3 — Dev Machine

```bash
kubectl get configmap,secret -l app=web
```

Output:

```
NAME                       DATA   AGE
configmap/app-config-v2    2      5m

NAME                    TYPE     DATA   AGE
secret/app-secret-v1    Opaque   1      5m
```

Label se configuration objects ek nazar mein mil jate hain, naam mein version saaf hai.

## Step 4 — Dev Machine

```bash
kubectl exec deploy/web -- ls -l /etc/app-secret/password
```

Output:

```
lrwxrwxrwx    1 root     root            15 Dec 29 08:00 /etc/app-secret/password -> ..data/password
```

Secret file mount se aaya hai, environment variable se nahi. Asal permission ..data ke andar wali file par 0400 hogi.

## Yaad rakhein

To production usool ye hain: configuration image se bahar, secret Git se bahar, access kam se kam, mount environment par tarjeeh, immutable object, review aur rotation ka plan. Agle topic mein update behavior ka asal sach dekhenge, environment, volume aur subPath teeno ka.
