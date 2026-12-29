# Worker Join, kubeconfig Aur Contexts

Control plane khara hai, ab worker jorna hai. Worker join ka matlab hai, nayi machine ka kubelet API server se apni pehchan banaye, certificate le, aur node register ho jaye. Is ke liye wohi prerequisites worker par bhi chahiye jo control plane par theen, swap band, kernel modules, containerd, kubelet aur kubeadm. Farq sirf itna hai ke worker par init nahi, join chalta hai. Ek saaf baat, join bhi is cluster par dobara nahi chalaya gaya, sequence asal hai, output format asal hai.

Join command ke do hisse samjhein. Token woh aarzi password hai jo worker ko pehli dafa andar aane deta hai, aur ye 24 ghante mein expire ho jata hai. Discovery token CA cert hash woh fingerprint hai jis se worker confirm karta hai ke woh asal control plane se baat kar raha hai, kisi nakli server se nahi. Token expire ho jaye to control plane par kubeadm token create --print-join-command se naya join command ban jata hai. Token kabhi public jagah share na karein, jis ke paas token hai woh node jor sakta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

**Warning:** Join token aur admin.conf dono cluster ki chabi hain. Inhein share, commit ya screen par asal shakal mein na dikhayein.

## Step 1 — YAML / Config (Dev Machine)

```yaml
# ~/.kube/config ki shakal (admin.conf se aati hai):
apiVersion: v1
kind: Config
clusters:
- cluster:
    certificate-authority-data: <base64-ca>
    server: https://192.168.1.20:6443
  name: kubernetes
users:
- name: kubernetes-admin
  user:
    client-certificate-data: <base64-cert>
    client-key-data: <base64-key>
contexts:
- context:
    cluster: kubernetes
    user: kubernetes-admin
  name: kubernetes-admin@kubernetes
current-context: kubernetes-admin@kubernetes
```

## Step 2 — Worker Node

```bash
sudo kubeadm join 192.168.1.20:6443 --token abcdef.0123456789abcdef --discovery-token-ca-cert-hash sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

Output:

```
This node has joined the cluster:
* Certificate signing request was sent to apiserver and a response was received.
* The Kubelet was informed of the new secure connection details.

Run 'kubectl get nodes' on the control-plane to see this node join the cluster.
```

Worker jud gaya, CSR approve ho kar kubelet ko certificate mil gaya. Token aur hash format ki misal hain.

## Step 3 — Control Plane Node

```bash
kubeadm token create --print-join-command
```

Output:

```
kubeadm join 192.168.1.20:6443 --token xyzabc.9876543210fedcba --discovery-token-ca-cert-hash sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

Token expire ho to naya join command yahan se banta hai.

## Step 4 — Dev Machine

```bash
kubectl get nodes
```

Output:

```
NAME            STATUS   ROLES           AGE   VERSION
control-plane   Ready    control-plane   30d   v1.38.0
worker-1        Ready    <none>          30d   v1.38.0
worker-2        Ready    <none>          30d   v1.38.0
```

Teenon nodes Ready hain, asal capture se mutabiq.

## Step 5 — Dev Machine

```bash
kubectl config get-contexts
```

Output:

```
CURRENT   NAME                          CLUSTER      AUTHINFO           NAMESPACE
*         kubernetes-admin@kubernetes   kubernetes   kubernetes-admin
```

Star wala current context hai, command isi cluster par jaye gi.

## Step 6 — Dev Machine

```bash
kubectl config current-context && kubectl config use-context kubernetes-admin@kubernetes
```

Output:

```
kubernetes-admin@kubernetes
Switched to context "kubernetes-admin@kubernetes".
```

Baray kaam se pehle current context confirm karna aadat banayein.

## Troubleshooting

Break wala nuqta: worker join ke baad NotReady rahe to pehle CNI check karein, phir kubelet ki service, journalctl -u kubelet se wajah milti hai. Aur agar kubectl connection refused de to ya API server band hai ya kubeconfig mein address ghalat hai. Agle topic mein dekhenge ke ek control plane gir jaye to cluster kaise bachta hai, HA control plane.

## Yaad rakhein

Break wala nuqta: worker join ke baad NotReady rahe to pehle CNI check karein, phir kubelet ki service, journalctl -u kubelet se wajah milti hai. Aur agar kubectl connection refused de to ya API server band hai ya kubeconfig mein address ghalat hai. Agle topic mein dekhenge ke ek control plane gir jaye to cluster kaise bachta hai, HA control plane.
