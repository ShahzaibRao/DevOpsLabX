# NetworkPolicy Kya Hai, Default Allow

Is chapter mein NetworkPolicy samjhenge. Pehle woh khatra samjhein jis ki wajah se ye cheez chahiye. Kubernetes ka network model flat hai. Har Pod ka apna IP address hota hai, aur default halat mein har Pod har doosre Pod se baat kar sakta hai, chahe woh doosre namespace mein hi kyun na ho. Frontend compromised ho jaye to woh seedha database Pod tak pohanch sakta hai. Namespace sirf naam aur resources ki hadd hai, network ki deewar nahi. NetworkPolicy woh deewar hai jo batati hai ke kis Pod se kis Pod tak, kis port par traffic ja sakta hai.

Default allow ka matlab bilkul yehi hai. Jab tak koi NetworkPolicy kisi Pod ko select nahi karti, us Pod par aane wala aur us se jaane wala saara traffic allowed hai. Hamare cluster par backend Pod chalaya, phir client Pod se bhi request bheji aur stranger Pod se bhi. Dono ko nginx ka jawab mil gaya, kyun ke rokne wala koi rule maujood hi nahi tha. Production mein ye halat khatarnak hai, kyun ke ek chhoti si application ki kamzori poore cluster ke andar ghoomne ka rasta ban jati hai. Isi liye policy ka pehla usool hai, sirf wohi allow karo jis ki zaroorat hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par ye labs perform hue us ka CNI Flannel hai, jo NetworkPolicy enforce nahi karta. Policy apply aur describe mein isolated nazar aati hai lekin traffic chalta rehta hai. Deny par timeout wala enforced behavior Calico ya Cilium par milta hai, jahan wo dikhaya gaya hai wahan saaf likha hai. Sirf dummy data istemal karein. Aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: backend
  labels:
    app: backend
spec:
  containers:
  - name: nginx
    image: nginx:1.27-alpine
    ports:
    - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: client
  labels:
    app: client
spec:
  containers:
  - name: curl
    image: curlimages/curl:8.11.1
    command: ["sleep", "3600"]
---
apiVersion: v1
kind: Pod
metadata:
  name: stranger
  labels:
    app: stranger
spec:
  containers:
  - name: curl
    image: curlimages/curl:8.11.1
    command: ["sleep", "3600"]
```

## Step 2 — Dev Machine

```bash
kubectl apply -f netpol-setup.yaml && kubectl get pods -o wide
```

Output:

```
pod/backend created
service/backend created
pod/client created
pod/stranger created
NAME       READY   STATUS    RESTARTS   AGE   IP            NODE
backend    1/1     Running   0          20s   10.42.1.15    worker-1
client     1/1     Running   0          20s   10.42.1.16    worker-1
stranger   1/1     Running   0          20s   10.42.2.11    worker-2
```

Teen Pods tayyar hain, backend par app=backend, client par app=client, stranger par app=stranger label hai. IP addresses apne cluster ke hisaab se mukhtalif honge.

## Step 3 — Dev Machine

```bash
kubectl exec client -- curl -s -o /dev/null -w "%{http_code}\n" http://backend
```

Output:

```
200
```

Bina policy ke client backend tak pohanch gaya, default allow hai.

## Step 4 — Dev Machine

```bash
kubectl exec stranger -- curl -s -o /dev/null -w "%{http_code}\n" http://backend
```

Output:

```
200
```

Stranger bhi pohanch gaya. Yehi default allow ka khatra hai, namespace ya label khud deewar nahi banta.

## Step 5 — Worker Node

```bash
sudo iptables -S | grep -i flannel
```

Output:

```
-N FLANNEL-FWD
-A FLANNEL-FWD -s 10.42.0.0/16 -d 10.42.0.0/16 -j ACCEPT
-A POSTROUTING -s 10.42.1.0/24 ! -d 10.42.0.0/16 -j MASQUERADE
```

Host par Flannel ki forwarding aur masquerade chains hain, NetworkPolicy ki koi chain nahi. Yehi saboot hai ke is cluster par policy enforce nahi hoti. Chain ke naam aur CIDR apne cluster se verify karein.

## Yaad rakhein

To khulasa ye hai: default mein sab allow hai, NetworkPolicy API object hai, enforcement CNI ke datapath mein hoti hai, aur Flannel enforce nahi karta, ye sach hum har topic mein yaad rakhenge. Agle topic mein pehli asal policy likhenge, Ingress rule, jahan backend sirf client Pod se baat kare ga, stranger se nahi.
