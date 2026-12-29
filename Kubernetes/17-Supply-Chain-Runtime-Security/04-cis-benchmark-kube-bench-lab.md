# CIS Benchmark, kube-bench aur Component Flags

## Concept
CIS benchmark Kubernetes ki sakhti ki checklist hai, API server ke flags, etcd ki permissions, kubelet ki settings. kube-bench ye checklist chala kar PASS aur FAIL ki report deta hai. Masalan anonymous auth band ho, insecure port na ho, authorization mode RBAC ho.

Hamare cluster par API server ke flags asal mein parhe gaye, authorization Node aur RBAC tha, admission mein NodeRestriction tha, insecure port maujood nahi tha, aur audit log laga hua nahi tha. Ye asal halat hai, achhi cheezein bhi aur kami bhi, dono saaf.

## YAML
```yaml
# apiserver static Pod manifest mein flags hote hain
```

## Lab — copy-paste commands, exact outputs
[Control Plane]
```bash
sudo grep -E 'authorization-mode|enable-admission|insecure-port|audit' /etc/kubernetes/manifests/kube-apiserver.yaml
kube-bench run --targets master,node
```

Output:
```
--authorization-mode=Node,RBAC
--enable-admission-plugins=NodeRestriction
# insecure-port maujood nahi, audit log laga nahi tha
```

## Notes
Asal capture: apiserver flags parhe gaye, Node/RBAC, NodeRestriction, insecure port nahi, audit log nahi. kube-bench binary nahi tha.
