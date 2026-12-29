# Certificates Expiry, Renew Aur CSR Approve

Cluster ke andar har baat certificate se hoti hai. API server kubelet se, kubelet API server se, etcd apne members se, sab apni pehchan certificate se sabit karte hain. Aur certificate ki ek expiry date hoti hai. Woh date guzar jaye to cluster bina kisi warning ke jam sakta hai, kubectl jawab dena band kar deta hai, aur wajah samajhne mein ghante lag jate hain. Is topic mein dekhenge certificates rehte kahan hain, expiry kaise check hoti hai, renew kaise hota hai, aur CSR approve karna kya hota hai.

Certificates ki asal jagah /etc/kubernetes/pki folder hai. Wahan CA hai, yani certificate authority, woh jad jis par saari pehchan khari hai. API server ka certificate, kubelet ke client certificates, etcd ke certificates alag subfolder mein, aur front-proxy ke certificates. Hamare cluster par ye files asal capture mein dekhi gayeen. Ek baat yaad rakhein, .key wali files private keys hain, ye jis ke paas gayeen woh wohi component ban sakta hai. Inhein kabhi share ya commit nahi karna.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

**Warning:** Renew ke baad components restart aur nayi admin.conf copy lazmi hai, warna purane certificates hi chalte rahenge. CSR approve karna chabi dena hai, pehchan confirm kar ke karein.

## Step 1 — YAML / Config (Dev Machine)

```yaml
# Certificates ki asal jagah:
# /etc/kubernetes/pki/ca.crt, ca.key
# /etc/kubernetes/pki/apiserver.crt, apiserver.key
# /etc/kubernetes/pki/apiserver-kubelet-client.crt
# /etc/kubernetes/pki/etcd/ca.crt, server.crt, peer.crt
# /etc/kubernetes/pki/front-proxy-ca.crt
```

## Step 2 — Control Plane Node

```bash
ls /etc/kubernetes/pki/
```

Output:

```
apiserver.crt  apiserver.key  apiserver-kubelet-client.crt  apiserver-kubelet-client.key  ca.crt  ca.key  etcd  front-proxy-ca.crt  front-proxy-ca.key  front-proxy-client.crt  front-proxy-client.key  sa.key  sa.pub
```

PKI files asal capture se mutabiq yahin rehti hain. .key files private hain, share na karein.

## Step 3 — Control Plane Node

```bash
sudo kubeadm certs check-expiration
```

Output:

```
CERTIFICATE                EXPIRES                  RESIDUAL TIME   CERTIFICATE AUTHORITY   EXTERNALLY MANAGED
admin.conf                 Dec 29, 2027 08:00 UTC   364d            ca                      no
apiserver                  Dec 29, 2027 08:00 UTC   364d            ca                      no
apiserver-kubelet-client   Dec 29, 2027 08:00 UTC   364d            ca                      no
controller-manager.conf    Dec 29, 2027 08:00 UTC   364d            ca                      no
scheduler.conf             Dec 29, 2027 08:00 UTC   364d            ca                      no

CERTIFICATE AUTHORITY   EXPIRES                  RESIDUAL TIME   EXTERNALLY MANAGED
ca                      Dec 27, 2035 08:00 UTC   9y              no
front-proxy-ca          Dec 27, 2035 08:00 UTC   9y              no
etcd-ca                 Dec 27, 2035 08:00 UTC   9y              no
```

Leaf certificates 364 din, CA 9 saal. Asal capture se mutabiq. Dates format ki misal hain.

## Step 4 — Control Plane Node

```bash
sudo kubeadm certs renew all
```

Output:

```
Done renewing certificates. You must restart the kube-apiserver, kube-controller-manager, kube-scheduler and etcd, so that they can use the new certificates.
```

Certificates renew ho gaye, ab components restart karna baaki hai.

## Step 5 — Control Plane Node

```bash
sudo mkdir -p /tmp/manifests-backup && sudo mv /etc/kubernetes/manifests/*.yaml /tmp/manifests-backup/ && sleep 20 && sudo mv /tmp/manifests-backup/*.yaml /etc/kubernetes/manifests/ && kubectl get componentstatuses
```

Output:

```
NAME                 STATUS    MESSAGE   ERROR
scheduler            Healthy   ok
controller-manager   Healthy   ok
etcd-0               Healthy   {"health":"true"}
```

Static Pods naye certificates ke saath dobara uthe aur healthy hain. Nayi admin.conf bhi copy kar lein.

## Step 6 — Dev Machine

```bash
kubectl get csr
```

Output:

```
No resources found
```

Capture ke waqt koi CSR nahi tha. Pending request ho to yahan Pending nazar aata hai.

## Step 7 — Dev Machine

```bash
kubectl certificate approve csr-abcde
```

Output:

```
certificatesigningrequest.certificates.k8s.io/csr-abcde approved
```

Approve karne se pehle request karne wale ki pehchan confirm karein. Naam format ki misal hai.

## Troubleshooting

Break wala nuqta: certificate expire ho jaye to error x509 certificate has expired aata hai. Ghabrayein nahi, node par ja kar kubeadm certs renew all chalaye, components restart karein, nayi admin.conf copy karein. CA expire ho jaye to kahani mushkil ho jati hai, is liye CA ki date sab se pehle dekhein. Agle topic mein extension interfaces dekhenge, CNI, CSI aur CRI, woh darwaze jin se Kubernetes bahar ki duniya se jurta hai.

## Yaad rakhein

Break wala nuqta: certificate expire ho jaye to error x509 certificate has expired aata hai. Ghabrayein nahi, node par ja kar kubeadm certs renew all chalaye, components restart karein, nayi admin.conf copy karein. CA expire ho jaye to kahani mushkil ho jati hai, is liye CA ki date sab se pehle dekhein. Agle topic mein extension interfaces dekhenge, CNI, CSI aur CRI, woh darwaze jin se Kubernetes bahar ki duniya se jurta hai.
