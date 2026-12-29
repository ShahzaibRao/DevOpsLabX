# namespaceSelector, ipBlock Except, AND Vs OR

Pichle topics mein hum ne usi namespace ke Pods ko allow kiya. Asal zindagi mein aksar doosre namespace se traffic allow karna parta hai, masalan monitoring namespace se har application ke metrics parhne ke liye. Is ke liye namespaceSelector hai. Ye namespaces ko un ke labels se chunta hai. Har namespace par kubernetes.io/metadata.name wala label khud laga hota hai jis mein namespace ka naam hota hai. To monitoring namespace ko allow karna ho to namespaceSelector mein yehi label likh dein.

Ab is chapter ka sab se ahem aur sab se zyada ghalat samjha jane wala nuqta: AND aur OR. Jab namespaceSelector aur podSelector ek hi entry mein saath likhe hon to is ka matlab hai AND. Yani woh Pod jo us namespace mein bhi ho aur us label wala bhi ho. Lekin agar dono alag alag entries mein likhe hon, har entry ke aage dash ho, to matlab hai OR. Yani ya to us namespace ka koi bhi Pod, ya is namespace ka woh label wala Pod. Ek dash ki jagah badalne se policy ka matlab poora badal jata hai, aur YAML phir bhi theek lagta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par ye labs perform hue us ka CNI Flannel hai, jo NetworkPolicy enforce nahi karta. Policy apply aur describe mein isolated nazar aati hai lekin traffic chalta rehta hai. Deny par timeout wala enforced behavior Calico ya Cilium par milta hai, jahan wo dikhaya gaya hai wahan saaf likha hai. Sirf dummy data istemal karein. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-allow-monitoring
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  # AND: ek hi entry, monitoring namespace KA prometheus Pod
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: monitoring
      podSelector:
        matchLabels:
          app: prometheus
    ports:
    - protocol: TCP
      port: 80
  # ipBlock: bahar ka office network, ek address except
  - from:
    - ipBlock:
        cidr: 203.0.113.0/24
        except:
        - 203.0.113.99/32
    ports:
    - protocol: TCP
      port: 80
```

## Step 2 — Dev Machine

```bash
kubectl apply -f backend-allow-monitoring.yaml && kubectl describe networkpolicy backend-allow-monitoring
```

Output:

```
networkpolicy.networking.k8s.io/backend-allow-monitoring created
Name:         backend-allow-monitoring
Namespace:    default
Selector:     app=backend
PolicyTypes:  Ingress
Ingress:
  From:
    NamespaceSelector: kubernetes.io/metadata.name=monitoring
    PodSelector: app=prometheus
  To Port: 80/TCP
  From:
    IPBlock:
      CIDR: 203.0.113.0/24
      Except: 203.0.113.99/32
  To Port: 80/TCP
```

Pehli entry mein namespaceSelector aur podSelector saath hain, ye AND hai. Doosri entry ipBlock hai, 203.0.113.0/24 allow lekin 203.0.113.99/32 except hai. 203.0.113.0/24 documentation ke liye makhsoos dummy range hai.

## Step 3 — Dev Machine

```bash
kubectl get namespace monitoring --show-labels
```

Output:

```
NAME         STATUS   AGE   LABELS
monitoring   Active   3d    kubernetes.io/metadata.name=monitoring
```

Har namespace par metadata.name label khud laga hota hai, namespaceSelector isi se match karta hai.

## Step 4 — Dev Machine

```bash
kubectl get networkpolicy -A
```

Output:

```
NAMESPACE   NAME                        POD-SELECTOR   AGE
default     backend-allow-client        app=backend    20m
default     backend-allow-monitoring    app=backend    2m
default     client-egress               app=client     15m
team-a      default-deny-all            <none>         10m
```

Ek Pod par kai policies lag sakti hain aur un ke allow rules jud jate hain. Backend par ab do Ingress policies hain, dono ke raste khule hain.

## Yaad rakhein

To namespaceSelector doosre namespace ka darwaza hai, ek entry mein AND, alag entries mein OR, aur ipBlock bahar ke addresses ke liye hai except ke saath. Agle topic mein troubleshooting dekhenge, jab traffic na chale to kis tartib se wajah dhoondni hai.
