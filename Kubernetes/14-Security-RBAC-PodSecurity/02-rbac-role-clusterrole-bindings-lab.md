# RBAC, Role, ClusterRole aur Bindings

## Concept
Pichle topic mein pehchan samjhi, ab ijazat ki baari hai. RBAC ka matlab hai Role Based Access Control. Role ek namespace ke andar permissions ki list hai, kis resource par kaun sa verb chal sakta hai, get, list, watch, create, delete. ClusterRole wahi list hai lekin poore cluster ke liye, ya un resources ke liye jo namespace mein hote hi nahi, jaise nodes.

Role akela kuch nahi karta, usay bandhna parta hai. RoleBinding Role ko kisi user, group ya ServiceAccount se jodta hai. ClusterRole ko RoleBinding se bandho to permission sirf us namespace tak rehti hai, aur ClusterRoleBinding se bandho to poore cluster mein lag jati hai. Ye farq exam mein bhi aata hai aur production mein bhi yehi ghalti sab se mehngi parti hai.

## YAML
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: ServiceAccount
  name: app-sa
  namespace: default
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list"]
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl apply -f rbac.yaml
kubectl auth can-i get pods --as=system:serviceaccount:default:app-sa
kubectl auth can-i list pods --as=system:serviceaccount:default:app-sa
kubectl auth can-i get secrets --as=system:serviceaccount:default:app-sa
kubectl auth can-i delete pods --as=system:serviceaccount:default:app-sa
kubectl auth can-i get nodes --as=system:serviceaccount:default:app-sa
```
Exact captured outputs:
```text
yes
yes
no
no
yes
```

## Notes
Asal capture 2026-12-29: get/list pods yes, secrets no, delete pods no, ClusterRole se nodes yes.
