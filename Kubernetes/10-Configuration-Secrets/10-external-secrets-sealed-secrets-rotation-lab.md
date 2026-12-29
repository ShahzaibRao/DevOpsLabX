# External Secrets, Sealed Secrets, Rotation Aur Checksum Rollout

Chapter ke aakhri topic mein woh sawal hai jo har production team poochti hai: Secret Git mein rakhna mana hai, to phir GitOps mein secret aaye kahan se? Do mashhoor jawab hain: External Secrets Operator aur Sealed Secrets. Dono ka maqsad ek hai, asal secret Git se bahar rahe, lekin tareeqa mukhtalif hai. Saath mein rotation aur checksum rollout bhi dekhenge jo configuration badalne par Pods ko khud restart kar deta hai.

External Secrets Operator mein asal secret bahar ke system mein rehta hai, masalan HashiCorp Vault, AWS Secrets Manager ya Azure Key Vault. Cluster mein ek ExternalSecret object likha jata hai jo sirf ishaara karta hai ke konsa secret kahan se lena hai. Operator us bahar ke system se value la kar cluster mein aam Secret bana deta hai, aur waqt waqt par refresh bhi karta rehta hai. Git mein sirf ishaara hai, asal value kabhi Git mein aayi hi nahi. Bara faida ye hai ke secret ki asal jagah ek hi hai aur rotation wahan se ho jati hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka (etcd encryption, External/Sealed Secrets) wahan saaf likha hai ke ye format ki misal hai. Sirf dummy secret istemal karein, asal password kabhi nahi. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
# ExternalSecret — realistic example, is cluster par perform nahi hua
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-external-secret
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: app-secret
  data:
  - secretKey: password
    remoteRef:
      key: production/app
      property: password
---
# SealedSecret — realistic example, encrypted value dummy hai
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: app-sealed-secret
spec:
  encryptedData:
    password: AgBy3i4OJSWK+PiTySYZZA9rO43cGDEQAxVdummyencryptedvalue
---
# Checksum annotation — Helm template ki misal
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  template:
    metadata:
      labels:
        app: web
      annotations:
        checksum/config: 8f14e45fceea167a5a36dedd4bea2543
    spec:
      containers:
      - name: web
        image: nginx:1.27-alpine
```

## Step 2 — Dev Machine

```bash
kubectl get externalsecret app-external-secret
```

Output:

```
NAME                  STORE           REFRESH INTERVAL   STATUS         READY
app-external-secret   vault-backend   1h                 SecretSynced   True
```

Operator ne bahar ke system se secret la kar cluster mein Secret bana diya. Ye realistic format ki misal hai, capture nahi hua.

## Step 3 — Dev Machine

```bash
kubeseal --format yaml < app-secret.yaml > app-sealed-secret.yaml && kubectl apply -f app-sealed-secret.yaml
```

Output:

```
sealedsecret.bitnami.com/app-sealed-secret created
```

Secret public key se encrypt ho kar Git ke qabil ban gaya, controller cluster mein asal Secret bana dega. Format ki misal hai.

## Step 4 — Dev Machine

```bash
kubectl rollout status deployment/web
```

Output:

```
deployment "web" successfully rolled out
```

Checksum badalne par rolling update khud ho gaya, saare Pods nayi configuration par hain.

## Yaad rakhein

Ek sach yahan bhi saaf kar dein: External Secrets aur Sealed Secrets hum ne is cluster par perform nahi kiye, in ki YAML misal ke tor par dikhayi jayegi, jhoota output nahi. To chapter ka khulasa: ConfigMap ghair-hassas configuration, Secret hassas data lekin base64 encryption nahi, mount tmpfs par ..data symlink ke saath, immutable tabdeeli ko deploy banata hai, update ka behavior teenon raaston mein mukhtalif hai, encryption at rest etcd ki hifazat hai, aur secret ka asal ghar Git se bahar hai. Agle chapter mein NetworkPolicy dekhenge, ke Pod se Pod ki baat cheet par pabandi kaise lagti hai.
