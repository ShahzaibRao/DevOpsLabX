# Encryption at Rest, etcd Mein Secret Mehfooz

Pichle topics mein dekha ke Secret base64 mein hota hai, encryption nahi. To sawal hai: Secret asal mein store kahan hota hai aur wahan mehfooz kaise hota hai? Har Kubernetes object ki tarah Secret bhi etcd mein store hota hai, jo control plane ka database hai. Default halat mein etcd mein Secret sirf base64 shakal mein para hota hai. Yani jis ke haath etcd ka backup ya data file lag jaye, wo saare Secret decode kar sakta hai. Encryption at rest is maslay ka hal hai.

Tareeqa ye hai ke API server ko ek EncryptionConfiguration file di jati hai jo batati hai ke konsay resources encrypt karne hain, aam tor par secrets, aur kis provider se. Sab se aam provider aescbc ya aesgcm hai jis mein ek 32 byte ki key di jati hai. Phir API server Secret ko etcd mein likhne se pehle encrypt kar deta hai, aur parhne par khud decrypt kar ke deta hai. Application aur Pod ke liye kuch nahi badalta, farq sirf etcd ke andar para data hai jo ab parha nahi ja sakta.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka (etcd encryption, External/Sealed Secrets) wahan saaf likha hai ke ye format ki misal hai. Sirf dummy secret istemal karein, asal password kabhi nahi. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
# EncryptionConfiguration — realistic example, is cluster par maujood nahi mili
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: c2VjcmV0LWtleS1mb3ItZW5jcnlwdGlvbi1kZW1vISE=
      - identity: {}
```

## Step 2 — Control Plane

```bash
sudo grep -r encryption-provider-config /etc/kubernetes/manifests/kube-apiserver.yaml
```

Output:

```
(no output — flag maujood nahi)
```

Is cluster par etcd encryption config nahi mili, ye asal capture ka sach hai. Encryption on honay ka dawa nahi karna.

## Step 3 — Control Plane

```bash
sudo ETCDCTL_API=3 etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key get /registry/secrets/default/app-secret
```

Output:

```
k8s:enc:aescbc:v1:key1:<encrypted-bytes>
```

Encryption on ho to etcd mein value is shakal mein nazar aati hai, k8s:enc nishan tasdeeq hai. Ye realistic format ki misal hai, is cluster par capture nahi hua.

## Step 4 — Dev Machine

```bash
kubectl get secrets --all-namespaces -o json | kubectl replace -f -
```

Output:

```
secret/app-secret replaced
secret/web-tls replaced
```

Encryption on karne ke baad purane Secret dobara likhne se wo bhi encrypt ho jate hain. Ye qadam asal cluster par ehtiyat se karein, format ki misal hai.

## Yaad rakhein

To encryption at rest Secret ko etcd mein encrypt kar ke rakhta hai, EncryptionConfiguration se lagta hai, purane Secret dobara likhne parte hain, aur hamare perform kiye cluster par ye maujood nahi tha, ye sach yaad rakhein. Agle aur aakhri topic mein External Secrets, Sealed Secrets, rotation aur checksum rollout dekhenge.
