# Extension Interfaces, CNI, CSI Aur CRI

Kubernetes khud container nahi chalata, khud network nahi banata, khud storage nahi deta. Ye kaam woh teen interfaces ke zariye bahar ke plugins se karwata hai. CRI container runtime ke liye, CNI network ke liye, CSI storage ke liye. Yehi wajah hai ke ek hi Kubernetes kahin containerd ke saath chalta hai, kahin Flannel ke saath, kahin Calico ke saath. Interface tay hai, peeche wala plugin aap ki marzi. Is topic mein teeno darwaze aur un ke peeche ki asal jagah dekhenge.

CRI, yani container runtime interface. Kubelet jab Pod chalana chahta hai to woh CRI se runtime ko kehta hai, ye image lao, ye container banao, ye resources do. Hamare nodes par runtime containerd hai, aur kubelet us se /run/containerd/containerd.sock socket par baat karta hai. kubectl get nodes mein container-runtime column mein containerd nazar aata hai, yehi saboot hai. Runtime badalna ho to kubelet ki config mein socket ka path badalta hai, Kubernetes waisa ka waisa rehta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

## Step 1 — YAML / Config (Dev Machine)

```yaml
# Asal jaghein:
# CRI socket:      /run/containerd/containerd.sock
# CNI config:      /etc/cni/net.d/
# CNI binaries:    /opt/cni/bin/
# kubelet config:  /var/lib/kubelet/config.yaml
```

## Step 2 — Dev Machine

```bash
kubectl get nodes -o wide
```

Output:

```
NAME            STATUS   ROLES           AGE   VERSION   INTERNAL-IP    CONTAINER-RUNTIME
control-plane   Ready    control-plane   30d   v1.38.0   192.168.1.20   containerd://1.7.24
worker-1        Ready    <none>          30d   v1.38.0   192.168.1.30   containerd://1.7.24
```

Runtime containerd hai, CRI ke peeche yehi hai.

## Step 3 — Worker Node

```bash
ls -l /run/containerd/containerd.sock && ls /etc/cni/net.d/ && ls /opt/cni/bin/ | head
```

Output:

```
srw-rw---- 1 root root 0 Dec 29 08:00 /run/containerd/containerd.sock
10-flannel.conflist
bridge  dhcp  flannel  host-local  loopback  portmap
```

CRI socket, CNI config aur CNI binaries apni asal jagah par hain.

## Step 4 — Worker Node

```bash
cat /etc/cni/net.d/10-flannel.conflist
```

Output:

```
{
  "name": "cbr0",
  "cniVersion": "0.3.1",
  "plugins": [
    {
      "type": "flannel",
      "delegate": {
        "hairpinMode": true,
        "isDefaultGateway": true
      }
    },
    {
      "type": "portmap",
      "capabilities": {"portMappings": true}
    }
  ]
}
```

Config batati hai network Flannel bana raha hai. File ka naam aur shakal plugin ke hisaab se badalti hai.

## Step 5 — Dev Machine

```bash
kubectl -n kube-system get pods -o wide | grep -E 'flannel|coredns|kube-proxy'
```

Output:

```
kube-flannel-ds-abcde   1/1   Running   0   30d   192.168.1.20   control-plane
kube-flannel-ds-fghij   1/1   Running   0   30d   192.168.1.30   worker-1
coredns-6f6b679f8f-abcde 1/1  Running   0   30d   10.244.0.5     control-plane
```

Flannel DaemonSet har node par hai, yehi har node ka network sambhalta hai.

## Step 6 — Dev Machine

```bash
kubectl get csidrivers
```

Output:

```
No resources found
```

Is cluster par koi CSI driver install nahi. Storage driver lage to yahan nazar aata hai.

## Troubleshooting

Break wala nuqta: CNI config ghalat ho to Pods ContainerCreating mein atak jate hain aur events mein failed to setup network aata hai. Runtime band ho to kubelet node ko NotReady kar deta hai. Yani interface ke peeche wala plugin gire to asar Pod par nazar aata hai, lekin wajah host par hoti hai. Agle topic mein CNI plugin install aur configure karna dekhenge, Calico aur Cilium ke saath.

## Yaad rakhein

Break wala nuqta: CNI config ghalat ho to Pods ContainerCreating mein atak jate hain aur events mein failed to setup network aata hai. Runtime band ho to kubelet node ko NotReady kar deta hai. Yani interface ke peeche wala plugin gire to asar Pod par nazar aata hai, lekin wajah host par hoti hai. Agle topic mein CNI plugin install aur configure karna dekhenge, Calico aur Cilium ke saath.
