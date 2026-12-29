# IPAM, Pod CIDR Allocation Aur CIDR Exhaustion

Har Pod ko IP milta hai, lekin ye IP aata kahan se hai aur khatam ho jaye to kya hota hai. IPAM, yani IP address management, woh nizam hai jo Pod ko IP deta hai aur wapas leta hai. Is ki buniyad PodCIDR hai. Cluster ka bara range, hamare yahan 10.244.0.0/16, controller-manager har node ko us mein se ek /24 tukra deta hai. Har node ke Pods usi tukre se IP lete hain. Capture mein har node ka /24 asal mein dekha gaya tha. Aaj yehi hisaab khol kar samjhenge.

Hisaab simple hai. /16 mein 65536 addresses hain. Har node ko /24 mila, yani 256 addresses, jin mein se kuch network aur broadcast mein jate hain, takreeban 254 Pods per node ki gunjaish. Aur /16 se /24 ke 256 tukre bante hain, yani zyada se zyada 256 nodes. Ye numbers cluster banate waqt tay ho jate hain. Baad mein Pod network barhana aasan nahi, aksar naya cluster banana parta hai. Is liye CIDR chunna pehle din ka sab se door-andesh faisla hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

## Step 1 — YAML / Config (Dev Machine)

```yaml
# Hisaab:
# Cluster Pod network: 10.244.0.0/16  (65536 addresses)
# Har node ko:         /24            (256 addresses, takreeban 254 Pods)
# Zyada se zyada nodes: 256
# Service network:     10.96.0.0/12   (alag range, takrao nahi)
```

## Step 2 — Dev Machine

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

Har node ko /24 mila hai, asal capture se mutabiq.

## Step 3 — Dev Machine

```bash
kubectl get pods -A -o wide | head -8
```

Output:

```
NAMESPACE     NAME                               READY   STATUS    IP            NODE
kube-system   coredns-6f6b679f8f-abcde           1/1     Running   10.244.0.5    control-plane
kube-system   coredns-6f6b679f8f-fghij           1/1     Running   10.244.1.5    worker-1
default       web-7d9f8c6b5-abcde                1/1     Running   10.244.2.15   worker-2
```

Pod ka IP us ke node ke PodCIDR se milta hai, teesra hissa node batata hai.

## Step 4 — Worker Node

```bash
ls /var/lib/cni/networks/cbr0/ | head
```

Output:

```
10.244.1.5
10.244.1.6
10.244.1.10
last_reserved_ip.0
```

host-local IPAM ka record node ki disk par hai, har file ek istemal shuda IP hai.

## Step 5 — Dev Machine

```bash
kubectl describe pod stuck-pod | tail -6
```

Output:

```
Events:
  Type     Reason                  Age   From     Message
  ----     ------                  ----  ----     -------
  Warning  FailedCreatePodSandBox  10s   kubelet  Failed to create pod sandbox: plugin type="flannel" failed (add): failed to allocate for range 0: no IP addresses available in range set: 10.244.1.0/24
```

Ye exhaustion ki shakal hai, node ka /24 bhar gaya. Event ka matlab parhna hi asal troubleshooting hai.

## Step 6 — Dev Machine

```bash
kubectl cluster-info dump | grep -m1 service-cluster-ip-range
```

Output:

```
"service-cluster-ip-range": "10.96.0.0/12"
```

Service CIDR Pod CIDR se alag hai, takrao nahi hota.

## Troubleshooting

Break wala nuqta: Pod IP na milne par pehle kubectl describe pod ke events parhein, phir node ka PodCIDR dekhein, phir CNI ke logs. Aksar wajah ya to bhara hua /24 hota hai ya CNI ka record purane Pods ke IP pakre baitha hota hai jo kab ke delete ho chuke. Agle aur aakhri topic mein multi-interface Pods dekhenge, jahan ek Pod ko ek se zyada network milte hain.

## Yaad rakhein

Break wala nuqta: Pod IP na milne par pehle kubectl describe pod ke events parhein, phir node ka PodCIDR dekhein, phir CNI ke logs. Aksar wajah ya to bhara hua /24 hota hai ya CNI ka record purane Pods ke IP pakre baitha hota hai jo kab ke delete ho chuke. Agle aur aakhri topic mein multi-interface Pods dekhenge, jahan ek Pod ko ek se zyada network milte hain.
