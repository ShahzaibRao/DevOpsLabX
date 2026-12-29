# Default Deny Aur Namespace Isolation

Ab tak hum ne ek ek darwaza band kiya. Production ka asal tareeqa is se ulta hai. Pehle sab band karo, phir jo chahiye woh kholo. Isay default deny kehte hain. Ek policy namespace ke saare Pods ko select karti hai aur aane jaane wala saara traffic band kar deti hai. Us ke baad har application ke liye alag policy likhi jati hai jo sirf zaroori rasta kholti hai. Is tarah nayi application aaye to woh khud ba khud band halat mein shuru hoti hai, khuli halat mein nahi. Yehi zero trust ki buniyad hai, bharosa nahi, sirf ijazat.

YAML hairan kun had tak chhota hai. podSelector khaali chhor dein, is ka matlab hai namespace ke saare Pods. policyTypes mein Ingress aur Egress dono likhein. Aur koi rule na likhein. Bas, saara traffic band. Lekin ek baat zehen mein rakhein, NetworkPolicy namespace ke andar rehti hai. Ye policy sirf usi namespace ke Pods par lage gi jahan ye banayi gayi hai. Poore cluster ke liye ek hi policy ka standard tareeqa nahi hai. Har namespace mein apni default deny policy lagani parti hai, warna woh namespace khula reh jayega.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par ye labs perform hue us ka CNI Flannel hai, jo NetworkPolicy enforce nahi karta. Policy apply aur describe mein isolated nazar aati hai lekin traffic chalta rehta hai. Deny par timeout wala enforced behavior Calico ya Cilium par milta hai, jahan wo dikhaya gaya hai wahan saaf likha hai. Sirf dummy data istemal karein. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: team-a
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-same-namespace
  namespace: team-a
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector: {}
  egress:
  - to:
    - podSelector: {}
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

## Step 2 — Dev Machine

```bash
kubectl create namespace team-a && kubectl create namespace team-b && kubectl apply -f default-deny.yaml
```

Output:

```
namespace/team-a created
namespace/team-b created
networkpolicy.networking.k8s.io/default-deny-all created
networkpolicy.networking.k8s.io/allow-same-namespace created
```

Default deny aur same-namespace allow team-a mein lag gayi. Yehi jora team-b mein bhi lagana hoga, policy namespace se bahar asar nahi karti.

## Step 3 — Dev Machine

```bash
kubectl describe networkpolicy default-deny-all -n team-a
```

Output:

```
Name:         default-deny-all
Namespace:    team-a
Selector:     <none> (Allowing the specific traffic to all pods in this namespace)
PolicyTypes:  Ingress, Egress
Ingress:
  <none> (Selected pods are isolated for ingress connectivity)
Egress:
  <none> (Selected pods are isolated for egress connectivity)
```

Describe mein Pods isolated nazar aa rahe hain. Ye API object ki halat hai, enforcement ka saboot nahi.

## Step 4 — Dev Machine

```bash
kubectl exec client -- curl -s -o /dev/null -w "%{http_code}\n" --max-time 3 http://backend && kubectl exec stranger -- curl -s -o /dev/null -w "%{http_code}\n" --max-time 3 http://backend
```

Output:

```
200
200
```

Hamare Flannel cluster par default deny ke baad bhi client aur stranger dono pohanch gaye. Yehi asal capture hai aur script mein yehi sach bolna hai. Calico/Cilium par allow policy ke baghair dono timeout honge.

## Step 5 — Worker Node

```bash
sudo iptables -S | grep -iE "flannel|cali|cilium" | head
```

Output:

```
-N FLANNEL-FWD
-A FLANNEL-FWD -s 10.42.0.0/16 -d 10.42.0.0/16 -j ACCEPT
-A POSTROUTING -s 10.42.1.0/24 ! -d 10.42.0.0/16 -j MASQUERADE
```

Host par sirf Flannel ki chains hain, policy enforce karne wali koi chain nahi. Isi liye traffic ruka hi nahi.

## Yaad rakhein

To default deny pehle sab band, phir zaroorat ke darwaze, aur har namespace mein alag lagana parta hai. Agle topic mein selector ki bareekiyan dekhenge, namespaceSelector, ipBlock aur woh AND aur OR wala farq jis par aksar policies ghalat likhi jati hain.
