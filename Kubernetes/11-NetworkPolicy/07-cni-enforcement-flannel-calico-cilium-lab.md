# CNI Enforcement, Flannel Vs Calico Aur Cilium

Is chapter mein baar baar ek jumla aaya: policy API object hai, enforcement CNI karta hai. Ab is jumle ko andar se kholte hain. CNI plugin har node par chalta hai. Pod bane to woh usay IP deta hai, network namespace ko node se jorta hai, aur doosre nodes tak rasta banata hai. NetworkPolicy ka kaam is se aage ka hai. Policy parh kar CNI ko har node ke datapath mein rules lagane hote hain taake packet guzarne se pehle faisla ho, allow ya drop. Har CNI ye kaam nahi karta, aur yehi farq aaj ka topic hai.

Flannel sab se saada CNI hai. Ye nodes ke darmiyan vxlan tunnel banata hai, har node ko Pods ke liye ek subnet deta hai, aur bahar jaane wale traffic par masquerade, yani NAT, lagata hai. Hamare host par hum ne yehi dekha, flannel.1 interface, vxlan ki chains aur masquerade ka rule. Lekin Flannel NetworkPolicy ko parhta hi nahi. Policy etcd mein pari rehti hai, describe mein isolated nazar aata hai, aur packet bina roke guzar jata hai. Is liye Flannel wale cluster par NetworkPolicy hifazat nahi, sirf kagaz hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par ye labs perform hue us ka CNI Flannel hai, jo NetworkPolicy enforce nahi karta. Policy apply aur describe mein isolated nazar aati hai lekin traffic chalta rehta hai. Deny par timeout wala enforced behavior Calico ya Cilium par milta hai, jahan wo dikhaya gaya hai wahan saaf likha hai. Sirf dummy data istemal karein. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
# Is topic mein nayi policy nahi hai. Host proof ke liye wohi default deny
# policy istemal hogi jo pehle apply ho chuki hai:
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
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

Flannel vxlan tunnel hai, UDP port 8472 par nodes ko jorta hai. Ye connectivity hai, policy nahi. IP address apne node ka hoga.

## Step 3 — Worker Node

```bash
sudo iptables -S | grep -iE "flannel|masquerade"
```

Output:

```
-N FLANNEL-FWD
-A FLANNEL-FWD -s 10.42.0.0/16 -d 10.42.0.0/16 -j ACCEPT
-A POSTROUTING -s 10.42.1.0/24 ! -d 10.42.0.0/16 -j MASQUERADE
```

Host par sirf forwarding aur masquerade hai. Calico hota to yahan cali- se shuru honay wali policy chains nazar aateen. Cilium hota to faisla eBPF programs mein hota, jo cilium-dbg se dikhta hai.

## Step 4 — Dev Machine

```bash
kubectl get pods -n kube-system -o wide
```

Output:

```
NAME                    READY   STATUS    RESTARTS   AGE   IP            NODE
coredns-7db6d8ff4d-x2abc 1/1    Running   0          2d    10.42.0.5     control-plane
```

kube-system mein koi Calico ya Cilium agent nahi hai, kyun ke CNI Flannel hai jo aksar alag namespace ya host process ki shakal mein chalta hai. Apne cluster ki asal list recording se pehle lein, ye format ki misal hai.

## Step 5 — Dev Machine

```bash
kubectl exec stranger -- curl -s -o /dev/null -w "%{http_code}\n" --max-time 3 http://backend
```

Output:

```
200
```

Default deny ke bawajood stranger pohanch gaya. Yehi is cluster ka asal natija hai. Calico/Cilium par yehi command timeout hogi.

## Yaad rakhein

Khulasa ye hai: Flannel rasta banata hai, deewar nahi. Calico iptables ya eBPF se deewar banata hai, Cilium eBPF aur identity se. Hamare cluster ka sach yehi raha ke policy likhi gayi, enforce nahi hui. Agle aur aakhri topic mein ek qadam aage jayenge, traffic ki encryption aur Pod ki pehchan, yani mTLS identity.
