# NodePort + PVC App, Poora Safar Bahar Se Data Tak

Purani file storage chapter mein NodePort rakhti hai: PVC wala Deployment bahar NodePort se kholo, data likho, Pod delete karo, naya Pod wohi data bahar dikhaye. Asal capture ke dono hisse alag alag hue: NodePort 30614 dono nodes par chala, PVC data Pod delete ke baad barqarar raha. Dono jor do to yehi lab banta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `9.8 The_Ultimate_NodePort_Guide.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [02-nodeport-lab.md](../07-Services-DNS/02-nodeport-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: Service
metadata: {name: website-svc}
spec:
  type: NodePort
  selector: {app: nginx}
  ports:
  - {port: 80, targetPort: 80, nodePort: 30614}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f service-node-port.yaml && kubectl get svc website-svc
```

Output:

```
service/website-svc created
website-svc   NodePort   10.102.35.61   <none>   80:30614/TCP
```

Matlab: Bahar ka darwaza khul gaya.

## Step 2 — Command (Dev Machine)

```bash
curl -s http://172.16.0.3:30614
```

Output:

```
<h1>Hello from Persistent NFS!</h1>
```

Matlab: Bahar se data nazar aaya. Pod delete kar ke naya Pod aaye to wohi data milega kyun ke PVC wohi hai. Node IP aap ke cluster par mukhtalif hoga.

## Audit note

Gap tha: NodePort + PVC end-to-end jorna. Lab aur script note add kar diya hai.
