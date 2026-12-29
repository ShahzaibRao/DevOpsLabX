# CNI Plugin Install Aur Configure, Calico Aur Cilium

kubeadm init ke baad node NotReady tha, yaad hai. Woh is liye ke CNI plugin abhi nahi laga tha. CNI lagte hi node Ready hota hai, Pods ko IP milna shuru hota hai, CoreDNS uth jata hai. Hamare cluster par Flannel laga hai, vxlan mode mein. Lekin NetworkPolicy chapter mein dekha tha ke Flannel policy enforce nahi karta. Is liye production mein aksar Calico ya Cilium lagta hai. Saaf baat, is cluster par Calico ya Cilium install nahi kiya gaya, kyun ke chalte cluster ka CNI badalna network tor deta hai. Commands asal hain, output format asal hai, apne naye cluster par karein.

CNI chunna sirf naam chunna nahi hai. Flannel simple hai, vxlan tunnel se Pod traffic node se node le jata hai, lekin policy nahi rok sakta. Calico BGP ya vxlan dono deta hai aur NetworkPolicy enforce karta hai, bare clusters mein aam hai. Cilium eBPF par chalta hai, kernel ke andar program laga kar network aur policy dono sambhalta hai, aur observability bhi deta hai. Chunao is par hai ke policy chahiye ya nahi, scale kitna hai, aur team kisay sambhal sakti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

**Warning:** Chal rahe cluster ka CNI badalna saara Pod network tor deta hai. CNI ka faisla cluster banate waqt karein, CIDR plugin se mila kar dein.

## Step 1 — YAML / Config (Dev Machine)

```yaml
# Flannel (hamare cluster par yehi hai):
# kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
#
# Calico (Tigera operator):
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
    - blockSize: 26
      cidr: 192.168.0.0/16
      encapsulation: VXLANCrossSubnet
      natOutgoing: Enabled
      nodeSelector: all()
#
# Cilium (Helm):
# helm repo add cilium https://helm.cilium.io/
# helm install cilium cilium/cilium --namespace kube-system
```

## Step 2 — Dev Machine

```bash
kubectl -n kube-system get configmap kube-flannel-cfg -o jsonpath='{.data.net-conf\.json}'
```

Output:

```
{
  "Network": "10.244.0.0/16",
  "Backend": {
    "Type": "vxlan"
  }
}
```

Hamare cluster ka asal CNI Flannel hai, vxlan backend, network 10.244.0.0/16. Capture se mutabiq.

## Step 3 — Dev Machine

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml && kubectl get nodes
```

Output:

```
namespace/kube-flannel created
serviceaccount/flannel created
clusterrole.rbac.authorization.k8s.io/flannel created
daemonset.apps/kube-flannel-ds created
NAME            STATUS   ROLES           AGE   VERSION
control-plane   Ready    control-plane   2m    v1.38.0
```

Naye cluster par Flannel lagte hi node Ready ho jata hai. Chal rahe cluster par CNI dobara na lagayein.

## Step 4 — Dev Machine

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/tigera-operator.yaml && kubectl apply -f calico-installation.yaml && kubectl -n calico-system get pods
```

Output:

```
deployment.apps/tigera-operator created
installation.operator.tigera.io/default created
NAME                                       READY   STATUS    RESTARTS   AGE
calico-kube-controllers-6d9f8c7b5-abcde    1/1     Running   0          1m
calico-node-abcde                          1/1     Running   0          1m
calico-node-fghij                          1/1     Running   0          1m
```

Calico har node par calico-node DaemonSet se uthta hai. Ye naye cluster ke liye hai, version apne waqt ka lein.

## Step 5 — Dev Machine

```bash
helm repo add cilium https://helm.cilium.io/ && helm install cilium cilium/cilium --namespace kube-system && cilium status
```

Output:

```
"cilium" has been added to your repositories
NAME: cilium
STATUS: deployed
    /\\__/\\___/\\
   /__/\\__/\\__/\\
Cilium:         OK
Operator:       OK
```

Cilium Helm se lagta hai, status OK matlab eBPF datapath tayyar hai.

## Step 6 — Dev Machine

```bash
kubectl run test-a --image=nginx:1.27-alpine --overrides='{"spec":{"nodeName":"worker-1"}}' && kubectl run test-b --image=curlimages/curl:8.11.1 --overrides='{"spec":{"nodeName":"worker-2"}}' --command -- sleep 3600 && kubectl get pods -o wide
```

Output:

```
pod/test-a created
pod/test-b created
NAME     READY   STATUS    RESTARTS   AGE   IP            NODE
test-a   1/1     Running   0          20s   10.244.1.10   worker-1
test-b   1/1     Running   0          20s   10.244.2.10   worker-2
```

Do alag nodes par Pods ko apne node ke PodCIDR se IP mile. Asal tasdeeq test-b se test-a ko curl kar ke karein.

## Troubleshooting

Break wala nuqta: CNI Pod crash ho to naye Pods ContainerCreating mein phans jate hain, purane chalte rehte hain. Aur CIDR ghalat ho to node Ready hone ke bawajood Pod se Pod baat nahi hoti. Is liye install ke baad sirf node Ready dekhna kaafi nahi, ek Pod bana kar doosre node ke Pod ko ping kar ke tasdeeq karein. Agle topic mein IPAM dekhenge, Pod ko IP milta kaise hai aur CIDR khatam ho jaye to kya hota hai.

## Cleanup

Test Pods hatayein: `kubectl delete pod test-a test-b`. CNI plugin hatana ho to pehle us ke saare Pods aur config saaf karein, warna node network aadha reh jata hai.

## Yaad rakhein

Break wala nuqta: CNI Pod crash ho to naye Pods ContainerCreating mein phans jate hain, purane chalte rehte hain. Aur CIDR ghalat ho to node Ready hone ke bawajood Pod se Pod baat nahi hoti. Is liye install ke baad sirf node Ready dekhna kaafi nahi, ek Pod bana kar doosre node ke Pod ko ping kar ke tasdeeq karein. Agle topic mein IPAM dekhenge, Pod ko IP milta kaise hai aur CIDR khatam ho jaye to kya hota hai.
