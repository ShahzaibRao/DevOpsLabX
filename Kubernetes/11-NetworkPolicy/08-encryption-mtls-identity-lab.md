# Node Aur Pod Level Encryption, mTLS Identity

NetworkPolicy tay karti hai ke kaun kis se baat kar sakta hai. Lekin do sawal baaki rehte hain. Pehla, baat cheet raste mein koi parh to nahi sakta. Doosra, samne wala waqai wohi hai jo woh keh raha hai. Pehle sawal ka jawab encryption hai, doosre ka jawab identity, yani pehchan. Is aakhri topic mein dono ko samjhenge, kyun ke sirf deewar kaafi nahi hoti, deewar ke andar ki guftagu bhi mehfooz aur pehchani hui honi chahiye.

Pehle node level encryption. Jab Pod ka packet ek node se doosre node tak jata hai to woh asal network par safar karta hai. Agar tunnel saada hai, jaise Flannel ki default vxlan, to packet waisa hi guzarta hai, koi beech mein parh sakta hai. WireGuard ya IPsec is safar ko encrypt kar deta hai. Calico WireGuard encryption de sakta hai, Cilium WireGuard ya IPsec dono de sakta hai. Har node ki apni key hoti hai, packet node se nikalne se pehle band ho jata hai aur doosre node par khulta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par ye labs perform hue us ka CNI Flannel hai, jo NetworkPolicy enforce nahi karta. Policy apply aur describe mein isolated nazar aati hai lekin traffic chalta rehta hai. Deny par timeout wala enforced behavior Calico ya Cilium par milta hai, jahan wo dikhaya gaya hai wahan saaf likha hai. Sirf dummy data istemal karein. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
# Misal 1: Calico mein WireGuard node encryption on karna
apiVersion: crd.projectcalico.org/v1
kind: FelixConfiguration
metadata:
  name: default
spec:
  wireguardEnabled: true
---
# Misal 2: Cilium mutual authentication (mTLS identity) ki policy shakal.
# Ye Cilium ki apni policy hai, standard NetworkPolicy nahi.
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: payment-only-checkout
spec:
  endpointSelector:
    matchLabels:
      app: payment
  ingress:
  - fromEndpoints:
    - matchLabels:
        app: checkout
    toPorts:
    - ports:
      - port: "8443"
        protocol: TCP
      # authentication (mTLS) ki asal setting Cilium version par munhasir hai,
      # recording se pehle apne version ki documentation se verify karein
```

## Step 2 — Worker Node

```bash
ip -d link show flannel.1
```

Output:

```
5: flannel.1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UNKNOWN mode DEFAULT
    vxlan id 1 local 192.168.1.30 dev eth0 srcport 0 0 dstport 8472
```

Hamare cluster ki tunnel saada vxlan hai, is mein encryption nahi. WireGuard hota to yahan wireguard interface aur us ki keys nazar aateen. IP address apne node ka hoga.

## Step 3 — Dev Machine

```bash
kubectl get networkpolicy -A
```

Output:

```
NAMESPACE   NAME                        POD-SELECTOR   AGE
default     backend-allow-client        app=backend    40m
default     client-egress               app=client     35m
team-a      default-deny-all            <none>         25m
```

Standard NetworkPolicy sirf IP, port aur selector ki baat karti hai. Identity aur mTLS is se aage ki teh hai jo service mesh ya Cilium deta hai.

## Step 4 — Control Plane

```bash
kubectl get serviceaccount -A
```

Output:

```
NAMESPACE     NAME      SECRETS   AGE
default       default   0         2d
kube-system   coredns   0         2d
```

Workload identity aksar service account se judti hai. mTLS certificates isi pehchan ko sabit karte hain aur chhoti muddat ke baad khud badal jate hain. List apne cluster ki hogi, ye format ki misal hai.

## Yaad rakhein

To is chapter ka khulasa: default allow khatra hai, Ingress aur Egress deewar hain, default deny buniyad hai, lekin enforcement CNI ke baghair kuch nahi, aur encryption aur mTLS us deewar ko mukammal karte hain. Agle chapter mein Ingress aur Gateway API dekhenge, ke bahar ka traffic cluster ke andar sahi application tak pohanchta kaise hai.
