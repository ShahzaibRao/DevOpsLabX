# Packet-Level Tools, tcpdump, ss, dig aur iptables

## Concept
Ab packet ki satah par utarte hain. ss -tlnp batata hai kaun si process kis port par sun rahi hai. Hamare cluster par node par ss se kubelet aur kube-proxy ke ports nazar aaye, ye host par saboot hai ke ye services asal mein kahan sunti hain.

iptables -t nat -L ya nft list ruleset mein Service ke rules dikhte hain, ClusterIP ka DNAT Pod IP ki taraf. tcpdump se packet pakro, Pod ke interface par ya node par, aur dekho packet aaya, gaya, jawab aaya ya nahi. dig DNS ka jawab aur waqt dikhata hai, ip route batata hai packet kis raaste jayega.

## YAML
```yaml
# tools node aur Pod ke andar chalte hain, YAML nahi
```

## Lab — copy-paste commands, exact outputs
[Worker Node + Dev Machine]
```bash
ss -tlnp
sudo iptables -t nat -L KUBE-SERVICES -n
ip route
dig web.default.svc.cluster.local
sudo tcpdump -i any port 80 -nn
```

Output:
```
LISTEN 0 4096 *:10250 *:* users:(("kubelet",pid=...))
LISTEN 0 4096 *:10256 *:* users:(("kube-proxy",pid=...))
```

## Notes
Asal capture: node par ss se kubelet/kube-proxy ports, Pod ke andar ip/netstat. tcpdump/iptables commands asal hain.
