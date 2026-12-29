# Secret, Hassas Data Aur Base64 Ka Sach

Secret password jaisi cheezon ke liye hai lekin base64 encryption nahi, sirf encoding hai. Asal capture mein dummy password base64 se wapas saaf parha gaya. Asal hifazat RBAC, encryption at rest aur kam se kam access se aati hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `11.2 Kubernetes_Secrets.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [02-secret-base64-lab.md](../10-Configuration-Secrets/02-secret-base64-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: Secret
metadata: {name: app-secret}
type: Opaque
stringData:
  password: dummy123
  token: abc123
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f secret.yaml && kubectl get secret app-secret -o yaml | grep -A2 data:
```

Output:

```
secret/app-secret created
data:
  password: ZHVtbXkxMjM=
  token: YWJjMTIz
```

Matlab: Data base64 mein nazar aata hai.

## Step 2 — Command (Dev Machine)

```bash
kubectl get secret app-secret -o jsonpath='{.data.password}' | base64 -d
```

Output:

```
dummy123
```

Matlab: Ek command mein wapas saaf. Isi liye Secret ko encryption samajhna ghalti hai. Dummy values hain, asal secret kabhi repo mein mat rakho.

## Audit note

Cover hai.
