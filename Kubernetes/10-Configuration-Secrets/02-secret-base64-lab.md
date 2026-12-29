# Secret, Base64 Encryption Nahi Hai

Pichle topic mein ConfigMap dekha, ghair-hassas configuration ke liye. Password, API key aur token wahan rakhna khatarnak hai. In ke liye Secret hai. Secret bhi key-value object hai, lekin is ka maqsad hassas data ko alag rakhna hai taake us par sakht access control lag sake, RBAC se sirf zaroori logon aur Pods ko ijazat mile, aur aage chal kar encryption bhi lag sake. Lekin pehli aur sab se ahem baat: Secret ka data base64 encoded hota hai, encrypted nahi. Encoding sirf shakal badalti hai, hifazat nahi karti.

Perform kar ke dekha. Ek dummy Secret banaya jis mein password ki value dummy123 thi. kubectl get secret -o yaml chalaya to data ke neeche ZHVtbXkxMjM= nazar aaya, dekhne mein ajeeb si string. Phir usay base64 -d se decode kiya to seedha dummy123 wapas mil gaya, bina kisi key ke, bina password ke. Yani jo bhi Secret parh sakta hai, wo asal value bhi parh sakta hai. Base64 ka kaam sirf itna hai ke binary data YAML aur JSON mein mehfooz tareeqay se safar kar sake. Isay hifazat samajhna sab se bari ghalat fehmi hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka (etcd encryption, External/Sealed Secrets) wahan saaf likha hai ke ye format ki misal hai. Sirf dummy secret istemal karein, asal password kabhi nahi. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  password: ZHVtbXkxMjM=
---
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","echo password length ${#DB_PASSWORD}; sleep 3600"]
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: app-secret
          key: password
  restartPolicy: Never
```

## Step 2 — Dev Machine

```bash
kubectl create secret generic app-secret --from-literal=password=dummy123
```

Output:

```
secret/app-secret created
```

Dummy password se Secret ban gaya. Asal secret kabhi command history mein is tarah na likhein, ye sirf dummy misal hai.

## Step 3 — Dev Machine

```bash
kubectl get secret app-secret -o yaml
```

Output:

```
apiVersion: v1
data:
  password: ZHVtbXkxMjM=
kind: Secret
metadata:
  name: app-secret
type: Opaque
```

Value base64 shakal mein nazar aati hai, chhupi hui lagti hai lekin hai nahi.

## Step 4 — Dev Machine

```bash
kubectl get secret app-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

Output:

```
dummy123
```

Bina kisi key ke decode ho gaya. Base64 encoding hai, encryption nahi. Ye asal capture hai.

## Step 5 — Dev Machine

```bash
kubectl logs secret-demo
```

Output:

```
password length 8
```

Pod ko secretKeyRef se value mili, hum ne value print nahi ki sirf length dikhayi, yehi achi aadat hai.

## Yaad rakhein

To Secret hassas data ka object hai, base64 sirf encoding hai encryption nahi, asal hifazat RBAC, encryption at rest aur mehdood access se aati hai. Agle topic mein dekhenge ke ConfigMap aur Secret volume mount ban kar Pod ke andar file ki shakal mein kaise aate hain, aur host par wo asal mein kahan hote hain.
