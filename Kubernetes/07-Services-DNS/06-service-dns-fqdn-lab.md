# Service DNS, Naam Se Address Kaise Banta Hai

Ab tak hum Service ke naam se call karte aaye hain, web-svc likha aur jawab aa gaya. Ye jaadu nahi, DNS hai. Cluster ke andar har Service ka ek DNS naam banta hai. Poora naam, jisay FQDN kehte hain, is shakal mein hota hai, web-svc.default.svc.cluster.local. Is mein pehle Service ka naam, phir namespace, phir svc, phir cluster.local jo cluster ka domain hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dns-test
  namespace: doosra
spec:
  containers:
  - name: test
    image: busybox:1.36
    command: ["sleep", "3600"]
```

## Step 2 — Command (Dev Machine)

```bash
kubectl exec deploy/web -- cat /etc/resolv.conf
```

Output:

```
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

Matlab: Nameserver CoreDNS hai, search domains short naam ko poora karte hain.

## Step 3 — Command (Dev Machine)

```bash
kubectl exec -n doosra dns-test -- nslookup web-svc
```

Output:

```
** server can't find web-svc: NXDOMAIN
```

Matlab: Doosre namespace se short naam nahi mila.

## Step 4 — Command (Dev Machine)

```bash
kubectl exec -n doosra dns-test -- nslookup web-svc.default.svc.cluster.local
```

Output:

```
Name:      web-svc.default.svc.cluster.local
Address 1: 10.96.14.20
```

Matlab: Poora FQDN likha to ClusterIP mil gaya.

## Yaad rakhein

To DNS naam ka poora pata hai, short naam sirf apne mohallay mein chalta hai. Agle topic mein CoreDNS ko kholenge, jo ye saare naam asal mein deta hai.
