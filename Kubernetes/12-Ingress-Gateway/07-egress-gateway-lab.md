# Egress Gateway, Cluster Se Bahar Jaane Wala Traffic

Ab tak baat bahar se andar aane wale traffic ki thi. Aaj rukh ulta karte hain, cluster ke andar se bahar jaane wala traffic, egress. Application ko bahar ki API bulani hai, payment gateway, maps service, koi SaaS. Default halat mein har Pod seedha bahar nikal sakta hai, jis node par Pod hai wahan se NAT ho kar. Masla do hain: pata nahi kaun kahan ja raha hai, aur bahar wali service ko source IP har dafa alag nazar aata hai, allowlist lagana mushkil ho jata hai.

Egress gateway is ka hal hai: bahar jaane wala saara traffic ek makhsoos darwaze se guzre. Pod seedha bahar nahi jata, pehle egress gateway tak jata hai, wahan se bahar nikalta hai. Is se teen faide milte hain. Ek, source IP fix ho jata hai, bahar wali service usi ek IP ko allowlist kar leti hai. Do, ek hi jagah log milta hai ke kaun si application kahan gayi. Teen, policy lag sakti hai ke sirf manzoor shuda domains par hi traffic jaye, baaki ruk jaye.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par asal capture hua wahan IngressClass koi nahi thi, Gateway API ki CRDs nahi theen, aur na Ingress controller tha na cert-manager. Ingress bana, host example.local, path / par web aur /api par api, TLS secret bhi bana, lekin ADDRESS khaali raha, controller ke baghair routing serve nahi hoti. Jahan install ke commands diye hain woh asal official tareeqe hain aur outputs un ka realistic format hain; apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Sirf dummy data istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: cilium.io/v2
kind: CiliumEgressGatewayPolicy
metadata:
  name: egress-to-payment
spec:
  selectors:
  - podSelector:
      matchLabels:
        app: checkout
  destinationCIDRs:
  - 203.0.113.0/24
  egressGateway:
    nodeSelector:
      matchLabels:
        egress-node: "true"
    interface: eth0
---
# Istio mein bahar ke host ki pehchan ServiceEntry se hoti hai
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: payment-api
spec:
  hosts:
  - api.payment.example.com
  ports:
  - number: 443
    name: https
    protocol: TLS
  resolution: DNS
  location: MESH_EXTERNAL
```

## Step 2 — Dev Machine

```bash
kubectl apply -f egress-policy.yaml
```

Output:

```
ciliumegressgatewaypolicy.cilium.io/egress-to-payment created
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Ye policy tab kaam kare gi jab cluster ka CNI Cilium ho aur egress gateway feature on ho.

## Step 3 — Dev Machine

```bash
kubectl exec checkout-7d9f8c6b5-abcde -- curl -s https://api.payment.example.com/health
```

Output:

```
{"status":"ok"}
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Traffic gateway node se NAT ho kar gaya, bahar wali service ko hamesha wohi fix source IP nazar aaye ga.

## Step 4 — Worker Node

```bash
sudo tcpdump -i eth0 -n host 203.0.113.10 and port 443 -c 3
```

Output:

```
IP 192.168.1.50.51234 > 203.0.113.10.443: Flags [S], seq 123456789, length 0
IP 203.0.113.10.443 > 192.168.1.50.51234: Flags [S.], seq 987654321, length 0
IP 192.168.1.50.51234 > 203.0.113.10.443: Flags [.], ack 1, length 0
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Gateway node par tcpdump se saboot milta hai ke bahar ka traffic isi node se nikal raha hai, source IP fix hai.

## Break / Troubleshoot

Egress policy lagane ke baad application bahar ki API tak na pohanchay to pehle dekhein destinationCIDRs mein asal IP hai ya nahi, domain ke IP badal sakte hain. Phir gateway node par tcpdump chala kar dekhein packet wahan tak aata bhi hai ya nahi. Packet na aaye to selector ka label match nahi ho raha.

## Cleanup

```bash
kubectl delete ciliumegressgatewaypolicy egress-to-payment
kubectl delete serviceentry payment-api
```

## Yaad rakhein

To khulasa ye hai: egress gateway bahar jaane wale traffic ko ek darwaze se guzarta hai, source IP fix, log ek jagah, aur domain allowlist se data chori ka raasta band. Agle topic mein darwaze ke IP ki kahani samjhenge, ke load-balancer IP cluster ke bahar announce kaise hota hai, BGP aur routing ki duniya.
