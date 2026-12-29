# Service, DNS aur NetworkPolicy Troubleshooting

## Concept
Application chal rahi hai lekin Service jawab nahi de rahi, to tartib se chalo. Pehle endpoints dekho, khaali hain to selector ya readiness ka masla hai. Phir Pod IP par seedha curl karo, wo chale aur Service IP na chale to kube-proxy ya iptables ka masla hai. Naam na chale lekin IP chale to DNS ka masla hai.

DNS ke liye Pod ke andar se nslookup service naam chalao, CoreDNS ke Pods aur un ke logs dekho. NetworkPolicy lagi ho to traffic chup chaap girta hai, koi error nahi aata, is liye policy ko shak ki fehrist mein rakho aur ek test Pod se dono taraf curl kar ke dekho.

## YAML
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
  - port: 80
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl get endpoints web
kubectl run test --rm -it --image=busybox -- sh
# test Pod ke andar:
wget -qO- http://<pod-ip>
wget -qO- http://web
nslookup web
kubectl get networkpolicy
```

Output:
```
NAME   ENDPOINTS          AGE
web    10.244.1.5:80      5m
# endpoints khaali hon to selector/readiness pehle check karo
```

## Notes
Commands asal hain, Pod ke andar ip/netstat saboot capture hua tha. Output format asal hai.
