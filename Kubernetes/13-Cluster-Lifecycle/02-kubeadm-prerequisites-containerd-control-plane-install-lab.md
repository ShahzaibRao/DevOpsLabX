# kubeadm Prerequisites, containerd Aur Control Plane Install

Pichle topic mein dekha components rehte kahan hain. Ab sawal hai, woh wahan pohanchte kaise hain. Jawab hai kubeadm, woh tool jo control plane khara karta hai, certificates banata hai, static manifests likhta hai aur worker ko join karne ka rasta deta hai. Ek saaf baat pehle: ye install steps is chal rahe cluster par dobara nahi chalaye gaye, kyun ke kubeadm init dobara chalana cluster ko tor deta hai. Commands asal sahi sequence mein hain, output ka format asal hai, aur ye kaam apne alag cluster par ehtiyat se karna hai.

Prerequisites pehle, warna init beech mein ruk jata hai. Har node par swap band hona chahiye, kyun ke kubelet memory ki guarantee swap ke saath nahi de sakta. Kernel modules overlay aur br_netfilter load hon, aur sysctl mein bridge traffic iptables se guzre aur IP forwarding on ho. Ye teen cheezein container networking ki buniyad hain. Hostname har node ka alag ho, aur waqt sab nodes par sync ho, warna certificates waqt ke farq par fail ho jate hain.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

**Warning:** `kubeadm init` sirf naye, khaali node par chalaye. Chal rahe cluster par dobara chalana usay tor de ga. Pehle snapshot ya backup lein.

## Step 1 — YAML / Config (Dev Machine)

```yaml
# /etc/containerd/config.toml mein ye line lazmi hai:
# [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
#   SystemdCgroup = true
#
# kubeadm init ka asal command neeche commands mein hai.
```

## Step 2 — Control Plane Node

```bash
sudo swapoff -a && sudo sed -i '/ swap / s/^/#/' /etc/fstab && free -h | grep -i swap
```

Output:

```
Swap:              0B          0B          0B
```

Swap band aur reboot ke baad bhi band rahe ga.

## Step 3 — Control Plane Node

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay && sudo modprobe br_netfilter
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
sudo sysctl --system | grep -E 'bridge-nf|ip_forward'
```

Output:

```
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
```

Kernel tayyar hai, bridge traffic iptables se guzre ga aur forwarding on hai.

## Step 4 — Control Plane Node

```bash
sudo apt-get update && sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd && containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd && systemctl is-active containerd
```

Output:

```
active
```

containerd chal raha hai aur cgroup driver systemd par set hai.

## Step 5 — Control Plane Node

```bash
kubeadm version
```

Output:

```
kubeadm version: &version.Info{Major:"1", Minor:"38", GitVersion:"v1.38.0"}
```

kubeadm v1.38 hai, kubelet aur kubectl bhi isi version ke hon aur apt-mark hold se pin hon.

## Step 6 — Control Plane Node

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=192.168.1.20
```

Output:

```
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Then you can deploy a pod network to the cluster.

You can now join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.1.20:6443 --token abcdef.0123456789abcdef \
    --discovery-token-ca-cert-hash sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

Init kamyab. Join command aur token sambhalein, token 24 ghante mein expire ho jata hai. Token aur hash format ki misal hain.

## Step 7 — Control Plane Node

```bash
mkdir -p $HOME/.kube && sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config && sudo chown $(id -u):$(id -g) $HOME/.kube/config && kubectl get nodes
```

Output:

```
NAME            STATUS     ROLES           AGE   VERSION
control-plane   NotReady   control-plane   1m    v1.38.0
```

NotReady is liye ke CNI plugin abhi install nahi hua. Ye kharabi nahi, agla step hai.

## Troubleshooting

Break wala hissa yaad rakhein. Init ke baad node NotReady nazar aye to aksar wajah CNI plugin ka na hona hai, network ke baghair node tayyar nahi mana jata. Aur agar preflight swap par ruke to swapoff kar ke /etc/fstab se bhi hatayein, warna reboot par masla wapas aye ga. Agle topic mein worker join karenge aur kubeconfig contexts samjhenge.

## Yaad rakhein

Break wala hissa yaad rakhein. Init ke baad node NotReady nazar aye to aksar wajah CNI plugin ka na hona hai, network ke baghair node tayyar nahi mana jata. Aur agar preflight swap par ruke to swapoff kar ke /etc/fstab se bhi hatayein, warna reboot par masla wapas aye ga. Agle topic mein worker join karenge aur kubeconfig contexts samjhenge.
