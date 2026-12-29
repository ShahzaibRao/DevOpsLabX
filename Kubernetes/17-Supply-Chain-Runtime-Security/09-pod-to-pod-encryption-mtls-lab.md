# Pod-to-Pod Encryption, WireGuard aur mTLS

## Concept
Cluster ke andar traffic aam tor par saaf text mein jata hai, ek node par baitha hamla-awar doosre Pod ki baatein sun sakta hai. Cilium WireGuard node se node tak traffic encrypt kar deta hai, application ko kuch badalna nahi parta. Istio mTLS Pod se Pod tak har connection par dono taraf certificate se pehchan aur encryption deta hai.

Farq ye hai, WireGuard network ki satah par hai aur tez hai, mTLS application ki satah par hai aur pehchan bhi deta hai ke kaun si service baat kar rahi hai. Dono ka maqsad ek hai, andar ki baat bahar na jaye.

## YAML
```yaml
# Cilium mein encryption on karna:
# cilium config set enable-wireguard true
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
cilium status
cilium encrypt status
kubectl get peerauthentication -A
istioctl proxy-status
```

Output:
```
# realistic format, is cluster ka capture nahi:
# Encryption: WireGuard
# is cluster mein CNI Flannel tha
```

## Notes
Saaf note: WireGuard/Istio is cluster mein nahi thay, CNI Flannel tha.
