# Architecture Recap, Components Kahan Rehte Hain

Is chapter mein cluster ki zindagi samjhenge, banana, barhana, upgrade karna aur bachana. Architecture pehle parh chuke hain, is liye repeat nahi karenge. Aaj sirf ye dekhenge ke har component asal mein rehta kahan hai, kyun ke jab cluster tootta hai to pehla sawal yehi hota hai, woh cheez kis machine par, kis file mein, kis process ki shakal mein hai. Control plane woh hissa hai jo faisle karta hai, worker woh hissa hai jahan aap ke Pods chalte hain. Ye naqsha zehen mein ho to baaki saara chapter asaan ho jata hai.

Control plane par 4 bare components hain. kube-apiserver darwaza hai, har kubectl command aur har controller isi se baat karta hai. etcd woh database hai jahan cluster ki saari state save hoti hai, har Pod, har Service, har Secret ka record. kube-scheduler faisla karta hai ke naya Pod kis node par jaye ga. kube-controller-manager woh loop chalata hai jo desired state aur actual state ka farq khatam karta rehta hai, Deployment ke 3 replicas chahiye aur 2 hain to teesra bana deta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

## Step 1 — YAML / Config (Dev Machine)

```yaml
# Koi naya YAML nahi. Asal jagah ye hai:
# /etc/kubernetes/manifests/etcd.yaml
# /etc/kubernetes/manifests/kube-apiserver.yaml
# /etc/kubernetes/manifests/kube-controller-manager.yaml
# /etc/kubernetes/manifests/kube-scheduler.yaml
```

## Step 2 — Dev Machine

```bash
kubectl cluster-info
```

Output:

```
Kubernetes control plane is running at https://192.168.1.20:6443
CoreDNS is running at https://192.168.1.20:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

API server ka address aur port 6443. IP apne cluster ka hoga.

## Step 3 — Dev Machine

```bash
kubectl get componentstatuses
```

Output:

```
NAME                 STATUS    MESSAGE   ERROR
scheduler            Healthy   ok
controller-manager   Healthy   ok
etcd-0               Healthy   {"health":"true"}
```

Teenon healthy hain, khaas taur par etcd. API server khud is list mein nahi aata.

## Step 4 — Dev Machine

```bash
kubectl get nodes -o wide
```

Output:

```
NAME            STATUS   ROLES           AGE   VERSION   INTERNAL-IP    OS-IMAGE             CONTAINER-RUNTIME
control-plane   Ready    control-plane   30d   v1.38.0   192.168.1.20   Ubuntu 24.04.2 LTS   containerd://1.7.24
worker-1        Ready    <none>          30d   v1.38.0   192.168.1.30   Ubuntu 24.04.2 LTS   containerd://1.7.24
worker-2        Ready    <none>          30d   v1.38.0   192.168.1.31   Ubuntu 24.04.2 LTS   containerd://1.7.24
```

Har node Ready, version v1.38, runtime containerd. Naam aur IP format ki misal hain.

## Step 5 — Control Plane Node

```bash
ls /etc/kubernetes/manifests/
```

Output:

```
etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml
```

Chaaron static Pod manifests yahin rehte hain, kubelet inhein parh kar chalata hai.

## Step 6 — Dev Machine

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR
```

Output:

```
NAME            PODCIDR
control-plane   10.244.0.0/24
worker-1        10.244.1.0/24
worker-2        10.244.2.0/24
```

Har node ko /24 PodCIDR mila hai, bare 10.244.0.0/16 ke andar se.

## Troubleshooting

Break kar ke samjhein. Agar kube-scheduler ka static Pod band ho jaye to cluster chal raha hota hai, purane Pods chalte rehte hain, lekin naye Pods Pending mein atak jate hain kyun ke unhein node dene wala koi nahi. Agar etcd band ho jaye to API server jawab dena band kar deta hai, kyun ke state parhne ki jagah hi nahi rahi. Isi liye har component ki jagah aur us ke band hone ka asar alag alag yaad rakhein. Agle topic mein kubeadm se yehi control plane khud khara karenge.

## Yaad rakhein

Break kar ke samjhein. Agar kube-scheduler ka static Pod band ho jaye to cluster chal raha hota hai, purane Pods chalte rehte hain, lekin naye Pods Pending mein atak jate hain kyun ke unhein node dene wala koi nahi. Agar etcd band ho jaye to API server jawab dena band kar deta hai, kyun ke state parhne ki jagah hi nahi rahi. Isi liye har component ki jagah aur us ke band hone ka asar alag alag yaad rakhein. Agle topic mein kubeadm se yehi control plane khud khara karenge.
