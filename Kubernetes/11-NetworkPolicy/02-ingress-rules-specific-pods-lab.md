# Ingress Rules, Sirf Specific Pods Se Allow

Pichle topic mein dekha ke default mein har Pod har Pod tak pohanch sakta hai. Ab pehli deewar banate hain. Backend Pod ko sirf client Pod se baat karni chahiye, stranger se nahi. Ye kaam Ingress rule karta hai. Ingress ka matlab hai Pod ke andar aane wala traffic. Policy backend ko select kare gi, aur kahe gi ke aane wala traffic sirf un Pods se allowed hai jin par app=client label hai, aur sirf port 80 par. Is ke ilawa jo bhi aayega, woh band.

YAML ko tukron mein parhein. podSelector mein app=backend likha, yani ye policy backend Pods par lage gi. policyTypes mein Ingress likha, yani hum sirf aane wale traffic ki baat kar rahe hain. Phir ingress ke neeche from mein podSelector app=client, yani kis se allow hai. Aur ports mein protocol TCP aur port 80, yani kis darwaze par allow hai. Ye teen sawal har policy mein hote hain: kis Pod par, kis se, kis port par. Ek bhi hissa ghalat likha to ya traffic ruk jayega ya deewar mein suraakh reh jayega.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par ye labs perform hue us ka CNI Flannel hai, jo NetworkPolicy enforce nahi karta. Policy apply aur describe mein isolated nazar aati hai lekin traffic chalta rehta hai. Deny par timeout wala enforced behavior Calico ya Cilium par milta hai, jahan wo dikhaya gaya hai wahan saaf likha hai. Sirf dummy data istemal karein. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-allow-client
spec:
  podSelector:
    matchLabels:
      app: backend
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
kubectl apply -f backend-allow-client.yaml && kubectl describe networkpolicy backend-allow-client
```

Output:

```
networkpolicy.networking.k8s.io/backend-allow-client created
Name:         backend-allow-client
Namespace:    default
Selector:     app=backend
PolicyTypes:  Ingress
Ingress:
  From:
    PodSelector: app=client
  To Port: 80/TCP
```

Policy backend ko select karti hai, sirf app=client se port 80/TCP allow hai. Describe ka ye output Flannel par bhi aisa hi aata hai, kyun ke ye API object ki shakal hai, enforcement ka saboot nahi.

## Step 3 — Dev Machine

```bash
kubectl exec client -- curl -s -o /dev/null -w "%{http_code}\n" --max-time 3 http://backend
```

Output:

```
200
```

Client allow hai, request kamyab hui. Enforcing CNI par bhi yehi natija hoga.

## Step 4 — Dev Machine

```bash
kubectl exec stranger -- curl -s -o /dev/null -w "%{http_code}\n" --max-time 3 http://backend
```

Output:

```
200
```

Hamare Flannel cluster par stranger bhi pohanch gaya, kyun ke Flannel enforce nahi karta. Calico/Cilium par yahan curl timeout hoga, masalan `curl: (28) Operation timed out after 3001 milliseconds`. Recording mein ye farq saaf bolna hai, timeout wala output is cluster ka asal output keh kar nahi dikhana.

## Step 5 — Dev Machine

```bash
kubectl get pods --show-labels
```

Output:

```
NAME       READY   STATUS    RESTARTS   AGE   LABELS
backend    1/1     Running   0          5m    app=backend
client     1/1     Running   0          5m    app=client
stranger   1/1     Running   0          5m    app=stranger
```

Labels ki spelling yahin se verify hoti hai. Policy ka podSelector inhi labels se match karta hai.

## Yaad rakhein

To Ingress rule aane wale traffic ki deewar hai, podSelector kis par, from kis se, ports kis darwaze par. Agle topic mein doosri simt dekhenge, Egress, jahan Pod bahar kahan ja sakta hai ye tay hota hai, aur wahan DNS wala mashhoor trap bhi aayega.
