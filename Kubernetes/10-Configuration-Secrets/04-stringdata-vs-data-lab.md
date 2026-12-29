# stringData vs data, Likho Saada Parho Encoded

Pichle topic mein Secret mount dekha. Ab ek chhota lekin roz kaam aane wala farq: Secret ki YAML mein do field hain, data aur stringData. data mein value pehle se base64 encoded likhni parti hai. stringData mein saada text likh dein, API server usay khud base64 mein badal kar data mein daal deta hai. Yani stringData sirf likhne ki sahulat hai, parhne par hamesha data hi milta hai.

Perform kar ke dekha: Secret ki YAML mein stringData ke neeche password dummy123 saada likha aur apply kar diya. Phir kubectl get secret -o yaml chalaya to stringData kahin nazar nahi aaya, sirf data ke neeche ZHVtbXkxMjM= tha. Yani API server ne likhte waqt hi tabdeeli kar di aur stringData ko mehfooz hi nahi kiya. Ye baat zehen mein rakhein: jo YAML aap ne likhi thi, cluster mein waisi ki waisi nahi milti.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka (etcd encryption, External/Sealed Secrets) wahan saaf likha hai ke ye format ki misal hai. Sirf dummy secret istemal karein, asal password kabhi nahi. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: stringdata-demo
type: Opaque
stringData:
  password: dummy123
  username: app-user
```

## Step 2 — Dev Machine

```bash
kubectl apply -f stringdata-demo.yaml && kubectl get secret stringdata-demo -o yaml
```

Output:

```
secret/stringdata-demo created
apiVersion: v1
data:
  password: ZHVtbXkxMjM=
  username: YXBwLXVzZXI=
kind: Secret
metadata:
  name: stringdata-demo
type: Opaque
```

stringData apply hotay hi data mein base64 ban gaya, stringData field wapas nahi milta. Ye asal capture hai.

## Step 3 — Dev Machine

```bash
echo -n dummy123 | base64
```

Output:

```
ZHVtbXkxMjM=
```

Haath se base64 banana ho to echo -n lazmi hai, warna newline bhi encode ho jati hai.

## Step 4 — Dev Machine

```bash
echo dummy123 | base64 | base64 -d | od -c | head -1
```

Output:

```
0000000   d   u   m   m   y   1   2   3  \n
```

Bina -n ke aakhir mein chhupa newline aa jata hai, yehi login fail ki khamosh wajah banti hai.

## Yaad rakhein

To data base64 hai, stringData likhne ki sahulat hai jo API server data mein badal deta hai, parhne par sirf data milta hai. Agle topic mein immutable ConfigMap aur Secret dekhenge, jahan data badalna hi mana ho jata hai.
