# API Server Access Restrict Karna

## Concept
API server cluster ka dil hai, jis ke paas us tak pohanch aur sahi pehchan hai woh cluster chala sakta hai. Is liye pehli hifazat ye hai ke API server har kisi ke liye khula na ho. Anonymous authentication band rakho, taake bina pehchan wali request andar hi na aaye. Aur network level par API server sirf un jagaho se accessible ho jahan se zaroorat hai.

Doosri hifazat authorization ki hai. Har user aur ServiceAccount ko kam se kam permission, aur system:masters jaise taqatwar group sirf chand logo ke paas. Kubelet ke liye Node authorizer aur NodeRestriction admission plugin hota hai, taake ek node sirf apne Pods aur apni maloomat badal sake, doosre node ki nahi.

## YAML
```yaml
# API server flags (control plane, misaal)
--anonymous-auth=false
--authorization-mode=Node,RBAC
--enable-admission-plugins=NodeRestriction
--audit-policy-file=/etc/kubernetes/audit-policy.yaml
--audit-log-path=/var/log/kubernetes/audit.log
```

## Lab — copy-paste commands, exact outputs
[Control Plane]
```bash
kubectl get pods -n kube-system
kubectl auth can-i '*' '*' --as=system:anonymous
```
Exact captured result: anonymous ko permission nahi mili.

## Notes
Flags asal kubeadm cluster par manifest mein hote hain; yahan values misaal ke tor par hain, apne cluster par verify karein.
