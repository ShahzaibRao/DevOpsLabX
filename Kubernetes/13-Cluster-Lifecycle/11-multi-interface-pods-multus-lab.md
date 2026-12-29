# Multi-Interface Pods, Multus Intro

Ab tak har Pod ko ek network interface mila, eth0, aur ek IP. Aam application ke liye yehi kaafi hai. Lekin kuch kaam aise hain jahan Pod ko doosra network bhi chahiye. Misal, ek network aam traffic ke liye aur doosra tez storage ya khaas hardware ke liye, ya ek interface company ke purane network se jura hua. Kubernetes khud ek hi interface deta hai. Doosra interface dene ka kaam Multus karta hai. Saaf baat, hamare cluster par Multus install nahi hai, ye taaruf hai, commands asal hain, output format asal hai, apne alag cluster par karein.

Multus khud ek CNI plugin hai jo meta-plugin kehlata hai. Kubelet jab Pod banata hai to woh Multus ko bulata hai, aur Multus aage asal plugins ko bulata hai, pehle woh jo eth0 banata hai, phir woh jo doosra interface banata hai. Yani Multus network nahi banata, woh kai networks ko ek Pod mein jorta hai. Pehla network default rehta hai, Service aur DNS usi par chalte hain. Baaki interfaces net1, net2 ke naam se aate hain aur un ka traffic application khud sambhalti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

**Warning:** Multus chalte cluster par lagana CNI ki tartib badal deta hai. Pehle apne alag cluster par mashq karein, aur extra network ka IPAM takrao se bachayein.

## Step 1 — YAML / Config (Dev Machine)

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: storage-net
  namespace: default
spec:
  config: '{
    "cniVersion": "0.3.1",
    "type": "macvlan",
    "master": "eth1",
    "mode": "bridge",
    "ipam": {
      "type": "whereabouts",
      "range": "192.168.50.0/24"
    }
  }'
---
apiVersion: v1
kind: Pod
metadata:
  name: dual-net-pod
  annotations:
    k8s.v1.cni.cncf.io/networks: storage-net
spec:
  containers:
  - name: app
    image: nginx:1.27-alpine
```

## Step 2 — Dev Machine

```bash
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset.yml && kubectl -n kube-system get pods -l app=multus
```

Output:

```
daemonset.apps/kube-multus-ds created
NAME                    READY   STATUS    RESTARTS   AGE
kube-multus-ds-abcde    1/1     Running   0          30s
kube-multus-ds-fghij    1/1     Running   0          30s
```

Multus DaemonSet har node par uthta hai. Ye apne alag cluster ke liye hai, hamare cluster par install nahi.

## Step 3 — Dev Machine

```bash
kubectl apply -f storage-net.yaml && kubectl get network-attachment-definitions
```

Output:

```
networkattachmentdefinition.k8s.cni.cncf.io/storage-net created
NAME          AGE
storage-net   10s
```

Doosra network define ho gaya, ab Pod annotation se maang sakta hai.

## Step 4 — Dev Machine

```bash
kubectl apply -f dual-net-pod.yaml && kubectl exec dual-net-pod -- ip -br addr
```

Output:

```
pod/dual-net-pod created
lo               UNKNOWN        127.0.0.1/8
eth0             UP             10.244.1.20/24
net1             UP             192.168.50.10/24
```

Pod ke paas do interfaces hain, eth0 cluster network par, net1 storage network par.

## Step 5 — Dev Machine

```bash
kubectl get pod dual-net-pod -o jsonpath='{.metadata.annotations.k8s\.v1\.cni\.cncf\.io/network-status}'
```

Output:

```
[{"name":"cbr0","interface":"eth0","ips":["10.244.1.20"]},{"name":"default/storage-net","interface":"net1","ips":["192.168.50.10"]}]
```

Multus har interface ka record annotation mein likh deta hai, troubleshooting yahin se shuru hoti hai.

## Troubleshooting

Break wala nuqta aur chapter ka khulasa. NAD ka naam ya namespace ghalat likha to Pod ContainerCreating mein atak jata hai aur event mein network attachment not found aata hai. Is chapter mein hum ne cluster ki poori zindagi dekhi, components kahan rehte hain, kubeadm se banana, worker jorna, HA, etcd backup, upgrade, certificates, interfaces, CNI, IPAM aur ab multi-interface Pods. Agle chapter mein security ki taraf jayenge, RBAC aur Pod security.

## Cleanup

Test Pod aur NAD hatayein: `kubectl delete pod dual-net-pod && kubectl delete network-attachment-definition storage-net`. Multus hatana ho to pehle saare multi-interface Pods band karein.

## Yaad rakhein

Break wala nuqta aur chapter ka khulasa. NAD ka naam ya namespace ghalat likha to Pod ContainerCreating mein atak jata hai aur event mein network attachment not found aata hai. Is chapter mein hum ne cluster ki poori zindagi dekhi, components kahan rehte hain, kubeadm se banana, worker jorna, HA, etcd backup, upgrade, certificates, interfaces, CNI, IPAM aur ab multi-interface Pods. Agle chapter mein security ki taraf jayenge, RBAC aur Pod security.
