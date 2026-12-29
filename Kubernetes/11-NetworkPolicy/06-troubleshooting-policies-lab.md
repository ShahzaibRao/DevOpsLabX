# Troubleshooting Policies, Traffic Kyun Nahi Chal Raha

Policy lag gayi aur application band ho gayi, ya policy lag gayi aur phir bhi sab chal raha hai. Dono surat mein ghabrana nahi, ek tartib se check karna hai. Pehla sawal hamesha yehi: mera CNI enforce karta bhi hai ya nahi. Hamare cluster par Flannel hai jo enforce nahi karta, is liye yahan policy ke baad bhi traffic chalna policy ki ghalti nahi, CNI ki hadd hai. Ye sawal pehle na poochha to ghanton YAML ko ghoorte rahenge aur wajah kahin aur hogi.

Doosra check labels ka hai. Policy jis Pod ko select kar rahi hai, kya woh waqai select ho raha hai. kubectl get pods --show-labels se asal labels dekhein aur policy ke podSelector se milayein. Ek harf ki ghalti, app=backend ki jagah app=backnd, aur policy kisi Pod par lagti hi nahi, ya ghalat Pod par lag jati hai. Saath namespace bhi check karein, policy usi namespace mein hai jahan Pod hai. kubectl get networkpolicy -A se saari policies ek nazar mein dikh jati hain, aksar purani bhooli hui policy hi asal wajah hoti hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par ye labs perform hue us ka CNI Flannel hai, jo NetworkPolicy enforce nahi karta. Policy apply aur describe mein isolated nazar aati hai lekin traffic chalta rehta hai. Deny par timeout wala enforced behavior Calico ya Cilium par milta hai, jahan wo dikhaya gaya hai wahan saaf likha hai. Sirf dummy data istemal karein. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
# Ghalat misal: label ki typing ghalti, policy kisi Pod ko select nahi karti
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-typo
spec:
  podSelector:
    matchLabels:
      app: backnd
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: client
    ports:
    - protocol: TCP
      port: 80
```

## Step 2 — Dev Machine

```bash
kubectl get networkpolicy -A && kubectl get pods --show-labels
```

Output:

```
NAMESPACE   NAME                        POD-SELECTOR   AGE
default     backend-allow-client        app=backend    25m
default     backend-typo                app=backnd     1m
NAME       READY   STATUS    RESTARTS   AGE   LABELS
backend    1/1     Running   0          30m   app=backend
client     1/1     Running   0          30m   app=client
stranger   1/1     Running   0          30m   app=stranger
```

backend-typo policy app=backnd dhoond rahi hai, aisa koi Pod hai hi nahi. Policy apply ho gayi, error koi nahi, asar bhi koi nahi. Labels milana pehla check hai.

## Step 3 — Dev Machine

```bash
kubectl describe networkpolicy backend-allow-client
```

Output:

```
Name:         backend-allow-client
Namespace:    default
Selector:     app=backend
PolicyTypes:  Ingress
Ingress:
  From:
    PodSelector: app=client
  To Port: 80/TCP
```

Describe se saaf pata chalta hai policy kis ko select karti hai, kis direction mein hai, kis se aur kis port par allow hai.

## Step 4 — Dev Machine

```bash
kubectl get endpoints backend && kubectl exec client -- nslookup backend
```

Output:

```
NAME      ENDPOINTS         AGE
backend   10.42.1.15:80     30m
Server:    10.43.0.10
Address:   10.43.0.10:53

Name:      backend.default.svc.cluster.local
Address:   10.43.5.21
```

Service ke peeche Pod maujood hai aur DNS jawab de raha hai. Endpoints khaali hon ya DNS timeout ho to wajah policy se pehle wahan hai. IP addresses apne cluster se verify karein.

## Step 5 — Worker Node

```bash
sudo iptables -S | grep -icE "cali|cilium"; sudo iptables -S | grep -i flannel | head -3
```

Output:

```
0
-N FLANNEL-FWD
-A FLANNEL-FWD -s 10.42.0.0/16 -d 10.42.0.0/16 -j ACCEPT
-A POSTROUTING -s 10.42.1.0/24 ! -d 10.42.0.0/16 -j MASQUERADE
```

Host par policy enforce karne wali koi chain nahi, sirf Flannel hai. Traffic na rukne ki wajah yehi hai, YAML nahi.

## Yaad rakhein

To tartib yaad rakhein: pehle CNI enforcement, phir labels aur namespace, phir policyTypes, phir alamat, DNS, refused ya timeout. Agle topic mein yehi CNI wali baat gehraai se kholenge, Flannel, Calico aur Cilium andar se policy lagate kaise hain.
