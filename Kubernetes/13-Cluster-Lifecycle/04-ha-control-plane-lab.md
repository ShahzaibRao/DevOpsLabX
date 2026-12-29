# HA Control Plane

Ab woh sawal jo har production cluster poochta hai, control plane wali machine gir jaye to kya hoga. Ek hi control plane ho to API server band, kubectl band, naye Pods schedule nahi hote, lekin chal rahe Pods chalte rehte hain kyun ke kubelet unhein sambhalta rehta hai. Yani application zinda, lekin cluster ka dimagh band. HA, yani high availability, ka matlab hai control plane ki kai copies, taake ek gire to doosri kaam sambhal le. Saaf baat, hamara cluster single control plane hai, ye design aur commands apne alag cluster ke liye hain, output format asal hai.

HA ki buniyad etcd hai. etcd Raft consensus se chalta hai, yani faisla tab hota hai jab aksariyat raazi ho. Isi liye etcd members hamesha odd number mein hote hain, 3 ya 5. 3 mein se 1 gir jaye to baaki 2 aksariyat bana lete hain, cluster chalta rehta hai. 2 members rakhna bekaar hai, ek gira to aksariyat khatam. Yehi wajah hai ke HA mein 3 control plane nodes aam hain, har ek par apna etcd, apna API server, apna scheduler aur controller-manager.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

**Warning:** `--control-plane-endpoint` pehle din tay karein. Baad mein badalna certificates aur har kubeconfig ko chhoota hai. Certificate-key cluster ki chabi hai, share na karein.

## Step 1 — YAML / Config (Dev Machine)

```yaml
# Pehle control plane par init (apne alag cluster par):
# sudo kubeadm init --control-plane-endpoint "192.168.1.10:6443" \
#   --upload-certs --pod-network-cidr=10.244.0.0/16
#
# 192.168.1.10 load balancer ka address hai, kisi ek node ka nahi.
# Certificates mein yehi endpoint likha jaye ga.
```

## Step 2 — Control Plane Node 1

```bash
sudo kubeadm init --control-plane-endpoint "192.168.1.10:6443" --upload-certs --pod-network-cidr=10.244.0.0/16
```

Output:

```
Your Kubernetes control-plane has initialized successfully!

You can now join any number of the control-plane nodes running the following command on each as root:

  kubeadm join 192.168.1.10:6443 --token abcdef.0123456789abcdef \
    --discovery-token-ca-cert-hash sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef \
    --control-plane --certificate-key 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef

Please note that the certificate-key gives access to cluster sensitive data, keep it secret!
```

Do join commands mile, ek control plane ke liye certificate-key ke saath, ek worker ke liye. Key format ki misal hai, asal key chhupayein.

## Step 3 — Control Plane Node 2

```bash
sudo kubeadm join 192.168.1.10:6443 --token abcdef.0123456789abcdef --discovery-token-ca-cert-hash sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef --control-plane --certificate-key 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

Output:

```
[control-plane] Using certificate key:
[control-plane] Downloading certificates from cluster...
[control-plane] Creating static Pod manifest for "kube-apiserver"
[control-plane] Creating static Pod manifest for "kube-controller-manager"
[control-plane] Creating static Pod manifest for "kube-scheduler"
[etcd] Creating static Pod manifest for local etcd

This node has joined the cluster and a new control plane instance was created.
```

Doosra control plane jud gaya, etcd ka naya member ban gaya.

## Step 4 — Dev Machine

```bash
kubectl get nodes
```

Output:

```
NAME              STATUS   ROLES           AGE   VERSION
control-plane-1   Ready    control-plane   1h    v1.38.0
control-plane-2   Ready    control-plane   20m   v1.38.0
control-plane-3   Ready    control-plane   10m   v1.38.0
worker-1          Ready    <none>          1h    v1.38.0
```

3 control plane nodes Ready hain. Ye HA cluster ki shakal hai, hamara maujooda cluster single control plane hai.

## Step 5 — Dev Machine

```bash
kubectl -n kube-system get pods -l component=kube-apiserver
```

Output:

```
NAME                             READY   STATUS    RESTARTS   AGE
kube-apiserver-control-plane-1   1/1     Running   0          1h
kube-apiserver-control-plane-2   1/1     Running   0          20m
kube-apiserver-control-plane-3   1/1     Running   0          10m
```

Har control plane par apna API server static Pod chal raha hai.

## Troubleshooting

Break kar ke sochna seekhein. 3 mein se 2 control plane gir jayein to etcd aksariyat kho deta hai, API server likhna band kar deta hai, cluster jam jata hai. Aur load balancer gire to API server zinda hone ke bawajood koi pohanch nahi sakta. Is liye HA sirf nodes barhana nahi, har hisse ka backup rakhna hai. Agle topic mein etcd ka backup aur restore dekhenge, kyun ke HA bhi woh ghalti nahi rokta jo aap khud kar dein, jaise galti se namespace delete karna.

## Yaad rakhein

Break kar ke sochna seekhein. 3 mein se 2 control plane gir jayein to etcd aksariyat kho deta hai, API server likhna band kar deta hai, cluster jam jata hai. Aur load balancer gire to API server zinda hone ke bawajood koi pohanch nahi sakta. Is liye HA sirf nodes barhana nahi, har hisse ka backup rakhna hai. Agle topic mein etcd ka backup aur restore dekhenge, kyun ke HA bhi woh ghalti nahi rokta jo aap khud kar dein, jaise galti se namespace delete karna.
