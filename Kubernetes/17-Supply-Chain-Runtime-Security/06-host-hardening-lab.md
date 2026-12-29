# Host Hardening, OS Footprint aur Network Exposure

## Concept
Node khud hamle ki satah hai. Host hardening ka matlab hai sirf zaroori services, band ports, waqt par updates, aur SSH sirf chaabi se. ss -tlnp se dekho node par kya sun raha hai, jo zaroori nahi wo band karo.

Hamare cluster par node par ss se kubelet aur kube-proxy ke ports nazar aaye, ye wohi hain jo hone chahiye. Least privilege IAM ka matlab hai node ke role ko sirf utni ijazat jitni kaam ki hai, zyada nahi.

## YAML
```yaml
# host par koi YAML nahi, node ki settings hain
```

## Lab — copy-paste commands, exact outputs
[Worker Node]
```bash
ss -tlnp
systemctl list-units --type=service --state=running
sudo ufw status
ls -la /etc/kubernetes/pki/
```

Output:
```
LISTEN *:10250 kubelet
LISTEN *:10256 kube-proxy
# sirf zaroori ports khule hon
```

## Notes
Asal capture: node par ss se kubelet/kube-proxy ports. Baaki commands asal host commands hain.
