# CoreDNS, Cluster Ke Naamon Ka Daftar

Naam dene wala asal daftar CoreDNS hai. Ye kube-system namespace mein Pods ki shakal mein chalta hai, aur us ke saamne ek Service hai jis ka ClusterIP 10.96.0.10 hai, wohi jo resolv.conf mein nameserver likha tha. Har Pod ka DNS sawal yahin aata hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
# Corefile ka asal hissa jo lab mein dekha gaya
.:53 {
    errors
    health
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure
        fallthrough in-addr.arpa ip6.arpa
    }
    forward . /etc/resolv.conf
    cache 30
    loop
    reload
    loadbalance
}
```

## Step 2 — Command (Dev Machine)

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Output:

```
NAME                       READY   STATUS    RESTARTS   AGE
coredns-xxxxxxxxxx-xxxxx   1/1     Running   0          1h
```

Matlab: CoreDNS Pods kube-system mein chalte hain.

## Step 3 — Command (Dev Machine)

```bash
kubectl get configmap coredns -n kube-system -o yaml | grep -A12 Corefile
```

Output:

```
Corefile: |
  .:53 {
      kubernetes cluster.local in-addr.arpa ip6.arpa
      forward . /etc/resolv.conf
      cache 30
      loop
      reload
      loadbalance
  }
```

Matlab: kubernetes, forward, cache, loop, reload, loadbalance plugins nazar aaye.

## Step 4 — Command (Dev Machine)

```bash
kubectl exec deploy/web -- nslookup ghalat-naam
```

Output:

```
** server can't find ghalat-naam: NXDOMAIN
```

Matlab: Ghalat naam par NXDOMAIN, daftar ne jawab diya ke naam hai hi nahi.

## Yaad rakhein

To CoreDNS cluster ka daftar hai, Corefile us ke usool hain. Aakhri topic mein host par ja kar dekhenge ke ClusterIP par gaya packet asal Pod tak pohonchta kaise hai, kube-proxy aur iptables ki kahani.
