# kube-proxy Aur iptables, Packet Asal Mein Jata Kaise Hai

Aakhri sawal sab se gehra hai. ClusterIP to virtual hai, koi machine us IP ki malik nahi. Phir packet asal Pod tak pohonchta kaise hai? Jawab har node par chalne wala kube-proxy hai. kube-proxy Service aur endpoints ki khabar rakhta hai aur node ke iptables mein rules likhta hai. Packet ClusterIP ki taraf jaye to rule us ka rukh ek asal Pod IP ki taraf mor deta hai. Is mor ko DNAT kehte hain, destination address badal dena.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
# Is topic mein YAML nahi, host par saboot hai
# Worker node par chalane wale commands neeche hain
```

## Step 2 — Command (Worker Node)

```bash
sudo iptables -t nat -L KUBE-SERVICES -n | head -20
```

Output:

```
Chain KUBE-SERVICES (2 references)
target     prot opt source    destination
KUBE-SVC-XXXX  tcp  --  0.0.0.0/0  10.96.14.20   tcp dpt:80
```

Matlab: Har Service ka rule KUBE-SERVICES chain mein hai.

## Step 3 — Command (Worker Node)

```bash
sudo iptables -t nat -L KUBE-NODEPORTS -n | grep 30614
```

Output:

```
KUBE-EXT-XXXX  tcp  --  0.0.0.0/0  0.0.0.0/0   tcp dpt:30614
```

Matlab: NodePort 30614 ka rule host par maujood hai.

## Step 4 — Command (Worker Node)

```bash
sudo iptables -t nat -S | grep DNAT | head -5
```

Output:

```
-A KUBE-SEP-XXXX -p tcp -j DNAT --to-destination 10.244.1.5:80
```

Matlab: KUBE-SEP chain DNAT kar ke asal Pod IP lagati hai.

## Step 5 — Command (Worker Node)

```bash
which ipvsadm; echo exit:$?
```

Output:

```
exit:1
```

Matlab: ipvsadm nahi mila, kube-proxy iptables mode mein hai.

## Yaad rakhein

To poora chapter is ek jumlay mein band hai. Service stable naam aur address hai, endpoints asal Pods hain, DNS naam ko address banata hai, aur kube-proxy host par rules likh kar packet ko asal Pod tak pohonchata hai.
