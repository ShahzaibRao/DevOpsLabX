# stringData vs data, Secret Saaf Likhna

stringData mein saaf value likho, Kubernetes khud base64 kar ke data mein rakh deta hai. Wapas parhne par stringData kabhi nazar nahi aata, sirf data milta hai. Asal capture mein yehi hua.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `11.4 Always_Use_`stringData`.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [04-stringdata-vs-data-lab.md](../10-Configuration-Secrets/04-stringdata-vs-data-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: Secret
metadata: {name: api-secret}
type: Opaque
stringData:
  username: admin
  password: dummy456
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f api-secret.yaml && kubectl get secret api-secret -o yaml | grep -A3 data:
```

Output:

```
secret/api-secret created
data:
  password: ZHVtbXk0NTY=
  username: YWRtaW4=
```

Matlab: stringData data mein badal gaya.

## Step 2 — Command (Dev Machine)

```bash
kubectl get secret api-secret -o jsonpath='{.data.password}' | base64 -d
```

Output:

```
dummy456
```

Matlab: Wohi dummy value wapas mili. Likhne mein stringData asaan hai, lekin file mein saaf secret phir bhi hai, repo mein mat daalo.

## Audit note

Cover hai.
