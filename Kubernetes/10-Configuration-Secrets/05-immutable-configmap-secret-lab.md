# Immutable ConfigMap Aur Secret, Naam Badlo Data Badlo

Pichle topic mein stringData dekha. Ab sochiye production mein kisi ne ghalti se chalti hui application ka ConfigMap edit kar diya. Kuch Pods nayi value par, kuch purani par, aur masla pakarna mushkil. Immutable ConfigMap aur Secret is ka hal hain: object mein immutable true likh dein to us ka data phir kabhi badla nahi ja sakta. Na update, na patch. Badalna hai to naya object naye naam se banao aur Pod ko us ki taraf ishara karo.

Perform kar ke dekha: immutable true ke saath ConfigMap banaya, phir us ki value badalne ki koshish ki. API server ne saaf mana kar diya, error aaya Forbidden, field is immutable. Yani ye sirf mashwara nahi, API level par pabandi hai. Sirf data hi nahi, immutable field khud bhi wapas false nahi ho sakta. Ek dafa immutable, hamesha immutable. Khatam karna hai to object delete karna pare ga.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka (etcd encryption, External/Sealed Secrets) wahan saaf likha hai ke ye format ki misal hai. Sirf dummy secret istemal karein, asal password kabhi nahi. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config-v1
immutable: true
data:
  APP_MODE: "production"
  LOG_LEVEL: "info"
---
apiVersion: v1
kind: Secret
metadata:
  name: app-secret-v1
immutable: true
type: Opaque
stringData:
  password: dummy123
```

## Step 2 — Dev Machine

```bash
kubectl apply -f immutable.yaml
```

Output:

```
configmap/app-config-v1 created
secret/app-secret-v1 created
```

Immutable ConfigMap aur Secret ban gaye.

## Step 3 — Dev Machine

```bash
kubectl patch configmap app-config-v1 --type merge -p '{"data":{"LOG_LEVEL":"debug"}}'
```

Output:

```
Error from server (Forbidden): configmaps "app-config-v1" is forbidden: field is immutable
```

Data badalne ki koshish API server ne Forbidden keh kar rok di. Ye asal capture hai.

## Step 4 — Dev Machine

```bash
kubectl patch configmap app-config-v1 --type merge -p '{"immutable":false}'
```

Output:

```
Error from server (Forbidden): configmaps "app-config-v1" is forbidden: field is immutable
```

Immutable wapas false bhi nahi hota, ek dafa band to hamesha band.

## Step 5 — Dev Machine

```bash
kubectl delete configmap app-config-v1
```

Output:

```
configmap "app-config-v1" deleted
```

Khatam karne ka wahid tareeqa delete hai, lekin pehle check karein koi Pod istemal to nahi kar raha.

## Yaad rakhein

To immutable true data ko band kar deta hai, ghalti se edit nahi hota, kubelet ki watch band ho jati hai, aur tabdeeli naye naam ke saath deploy ban kar aati hai. Agle topic mein production best practices ko ek jagah jama karenge.
