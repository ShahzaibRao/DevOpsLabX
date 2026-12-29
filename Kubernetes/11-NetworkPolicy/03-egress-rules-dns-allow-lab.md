# Egress Rules Aur DNS Allow Karna

Pichle topic mein aane wala traffic band kiya. Ab jaane wala traffic, yani Egress. Sochiye client Pod compromised ho gaya. Woh cluster ke andar har jagah scan kar sakta hai, aur bahar internet par data bhi bhej sakta hai. Egress policy ye tay karti hai ke Pod bahar kis kis se baat kar sakta hai. Client ko sirf backend se baat karni hai, to policy kahe gi, jaane wala traffic sirf app=backend wale Pods ko, port 80 par allowed hai. Baaki sab band.

Lekin yahan woh mashhoor trap hai jis par sab phanste hain. Jaise hi Egress policy lagi, client ka backend tak pohanchna bhi band ho gaya, halanke backend allow tha. Wajah DNS hai. Client pehle backend naam ko IP address mein badalta hai, aur ye sawal CoreDNS ko jata hai jo kube-system namespace mein chalta hai. DNS allow nahi kiya to naam resolve hi nahi hota, aur request wahi ruk jati hai. IP address seedha likh dein to chal jayega, naam likhein to nahi chalega. Ye alamat dekh kar hi pehchan lein ke DNS band hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par ye labs perform hue us ka CNI Flannel hai, jo NetworkPolicy enforce nahi karta. Policy apply aur describe mein isolated nazar aati hai lekin traffic chalta rehta hai. Deny par timeout wala enforced behavior Calico ya Cilium par milta hai, jahan wo dikhaya gaya hai wahan saaf likha hai. Sirf dummy data istemal karein. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: client-egress
spec:
  podSelector:
    matchLabels:
      app: client
  policyTypes:
  - Egress
  egress:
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
  - to:
    - podSelector:
        matchLabels:
          app: backend
    ports:
    - protocol: TCP
      port: 80
```

## Step 2 — Dev Machine

```bash
kubectl apply -f client-egress.yaml && kubectl describe networkpolicy client-egress
```

Output:

```
networkpolicy.networking.k8s.io/client-egress created
Name:         client-egress
Namespace:    default
Selector:     app=client
PolicyTypes:  Egress
Egress:
  To:
    NamespaceSelector: kubernetes.io/metadata.name=kube-system
    PodSelector: k8s-app=kube-dns
  To Port: 53/UDP, 53/TCP
  To:
    PodSelector: app=backend
  To Port: 80/TCP
```

Client sirf DNS (port 53 UDP+TCP) aur backend (port 80) tak ja sakta hai. Pehla rule DNS trap ka hal hai.

## Step 3 — Dev Machine

```bash
kubectl exec client -- curl -s -o /dev/null -w "%{http_code}\n" --max-time 3 http://backend
```

Output:

```
200
```

Naam resolve bhi hua aur request bhi pohanchi, kyun ke DNS aur backend dono allow hain. Flannel par ye policy ke baghair bhi chalega, enforcing CNI par DNS rule hata dein to yahan naam resolve nahi hoga.

## Step 4 — Dev Machine

```bash
kubectl exec client -- nslookup backend
```

Output:

```
Server:    10.43.0.10
Address:   10.43.0.10:53

Name:      backend.default.svc.cluster.local
Address:   10.43.5.21
```

DNS jawab de raha hai. Enforcing CNI par DNS rule ghayab ho to yehi command timeout hogi, jab ke backend ke IP par curl phir bhi chalega. IP addresses apne cluster se verify karein.

## Step 5 — Dev Machine

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns --show-labels
```

Output:

```
NAME                       READY   STATUS    RESTARTS   AGE   LABELS
coredns-7db6d8ff4d-x2abc   1/1     Running   0          2d    k8s-app=kube-dns
```

CoreDNS Pods par k8s-app=kube-dns label hai, policy ka podSelector isi se match karta hai. Pod naam apne cluster ka hoga.

## Yaad rakhein

To Egress jaane wale traffic ki deewar hai, aur DNS allow karna us ki pehli shart hai, warna naam hi resolve nahi hoga. Agle topic mein sab se sakht shakal dekhenge, default deny, jahan pehle sab band hota hai, phir zaroorat ke mutabiq darwaze khulte hain.
