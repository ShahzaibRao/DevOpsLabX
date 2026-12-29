# Routing Se Networks Expose Karna, BGP Aur Load-Balancer IP Announcement

Pichle topic mein traffic ka darwaza fix hua, aaj sawal ye hai ke darwaze ka IP bahar ki duniya tak pohanchta kaise hai. Cloud par LoadBalancer Service banayein to cloud provider khud ek IP de deta hai aur routing bhi sambhal leta hai. Lekin apni machineon par, bare-metal par, koi cloud nahi hota. Service LoadBalancer type ki bana dein to EXTERNAL-IP hamesha pending rehta hai. Yehi woh khaali jagah hai jahan MetalLB jaisi cheezein aati hain, jo cluster ke andar se IP de kar bahar announce karti hain.

Announce karne ke do mashhoor tareeqe hain. Pehla Layer 2 mode: ek node ARP ya NDP se kehta hai ke ye IP mera hai, saara traffic usi node par aata hai, woh aage Pods mein baant deta hai. Saada hai, lekin woh node gir jaye to doosra node IP sambhalta hai, kuch second ka waqfa aata hai, aur saara traffic ek node se guzarta hai. Doosra BGP mode: cluster ke nodes router se BGP peering karte hain aur IP ko route ki shakal mein announce karte hain, bilkul waisay jaisay internet par networks announce hote hain.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par asal capture hua wahan IngressClass koi nahi thi, Gateway API ki CRDs nahi theen, aur na Ingress controller tha na cert-manager. Ingress bana, host example.local, path / par web aur /api par api, TLS secret bhi bana, lekin ADDRESS khaali raha, controller ke baghair routing serve nahi hoti. Jahan install ke commands diye hain woh asal official tareeqe hain aur outputs un ka realistic format hain; apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Sirf dummy data istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: main-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.1.240-192.168.1.250
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: main-l2
  namespace: metallb-system
spec:
  ipAddressPools:
  - main-pool
---
apiVersion: metallb.io/v1beta1
kind: BGPPeer
metadata:
  name: router
  namespace: metallb-system
spec:
  myASN: 64512
  peerASN: 64513
  peerAddress: 192.168.1.1
---
apiVersion: metallb.io/v1beta1
kind: BGPAdvertisement
metadata:
  name: main-bgp
  namespace: metallb-system
spec:
  ipAddressPools:
  - main-pool
```

## Step 2 — Dev Machine

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.9/config/manifests/metallb-native.yaml
```

Output:

```
namespace/metallb-system created
customresourcedefinition.apiextensions.k8s.io/ipaddresspools.metallb.io created
customresourcedefinition.apiextensions.k8s.io/l2advertisements.metallb.io created
daemonset.apps/speaker created
deployment.apps/controller created
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. MetalLB ke do hisse hain, controller IP deta hai, speaker har node par announce karta hai.

## Step 3 — Dev Machine

```bash
kubectl apply -f metallb-pool.yaml && kubectl get svc web
```

Output:

```
ipaddresspool.metallb.io/main-pool created
l2advertisement.metallb.io/main-l2 created
NAME   TYPE           CLUSTER-IP     EXTERNAL-IP     PORT(S)        AGE
web    LoadBalancer   10.43.10.20    192.168.1.240   80:31234/TCP   1m
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. EXTERNAL-IP mil gaya, pending khatam. Ye IP pool ki range se aaya hai.

## Step 4 — Worker Node

```bash
ip route get 192.168.1.240
```

Output:

```
192.168.1.240 dev eth0 src 192.168.1.30 uid 1000
    cache
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Bahar ki machine se route dekhein to IP seedha cluster ke node ki taraf jata nazar aata hai. BGP mode mein yehi route router ki table mein hota hai.

## Break / Troubleshoot

EXTERNAL-IP pending rahe to pehle dekhein IPAddressPool bana hai ya nahi aur us ke saath L2Advertisement ya BGPAdvertisement hai ya nahi. Pool akela kaafi nahi, advertisement ke baghair IP announce nahi hota. MetalLB controller ke logs mein wajah saaf likhi hoti hai.

## Cleanup

```bash
kubectl delete -f metallb-pool.yaml
```

## Yaad rakhein

To khulasa ye hai: bare-metal par LoadBalancer IP MetalLB deta hai, Layer 2 mode saada hai, BGP mode router ko route announce kar ke traffic kai nodes par baant-ta hai aur failover tez karta hai. Agle topic mein ek cluster se aage badhenge, kai clusters ke darmiyan service discovery aur load balancing.
