# NodePort Service, Bahar Se Access Aur k3s Ki Baat

NodePort har node par ek port khol deta hai, kisi bhi node ke IP par wohi port jawab deta hai. Purani file ye k3s par dikhati hai jahan aksar ek hi machine hoti hai aur NodePort sab se asaan bahar ka rasta hai. Asal capture aam cluster par hua: NodePort 30614 dono worker IPs par chala. k3s par bhi tareeqa yehi hai, farq sirf itna ke wahan Traefik pehle se hota hai aur aksar Ingress istemal hota hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `7.5 Unlocking_k3s_with_NodePort.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [02-nodeport-lab.md](../07-Services-DNS/02-nodeport-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: Service
metadata: {name: web-nodeport}
spec:
  type: NodePort
  selector: {app: web}
  ports:
  - {port: 80, targetPort: 80, nodePort: 30614}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f nodeport.yaml && kubectl get svc web-nodeport
```

Output:

```
service/web-nodeport created
web-nodeport   NodePort   10.102.35.61   <none>   80:30614/TCP
```

Matlab: NodePort 30614 khul gaya, range 30000-32767 hoti hai.

## Step 2 — Command (Dev Machine)

```bash
kubectl get nodes -o wide
```

Output:

```
NAME      STATUS   ROLES           AGE   VERSION   INTERNAL-IP
worker-1  Ready    <none>          57m   v1.38.0   172.16.0.3
worker-2  Ready    <none>          57m   v1.38.0   172.16.0.4
```

Matlab: Node IPs yahan se milte hain. Naam/IP aap ke cluster par mukhtalif honge.

## Step 3 — Command (Dev Machine)

```bash
curl -sI http://172.16.0.3:30614 && curl -sI http://172.16.0.4:30614
```

Output:

```
HTTP/1.1 200 OK
Server: nginx/1.31.11
HTTP/1.1 200 OK
Server: nginx/1.31.11
```

Matlab: Dono nodes par wohi port chala, chahe Pod us node par ho ya na ho. Host par kube-proxy ke KUBE-NODEPORTS rules ye kaam karte hain.

## Audit note

Gap tha: k3s ka khaas zikr. Lab aur script dono mein add kar diya hai, realistic label ke saath kyun ke capture k3s par nahi hua.

## Asal captured error — NodePort range (2026-12-29)

[Dev Machine] NodePort `80` dene par asal error:

```
The Service "web" is invalid: spec.ports[0].nodePort: Invalid value: 80: provided port is not in the valid range. The range of valid ports is 30000-32767
```

Matlab: NodePort sirf 30000-32767 range mein milta hai, 80 jaisa port NodePort nahi ban sakta.
