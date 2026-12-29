# CRD Banana aur Custom Resource Istemal Karna

## Concept
CustomResourceDefinition, yani CRD, Kubernetes ko ek nayi cheez sikhata hai. Aap batate hain ke Widget naam ki ek cheez hai, us ke fields ye hain, aur phir kubectl get widgets bilkul pods ki tarah chalta hai. API server usay etcd mein save karta hai, validation bhi karta hai agar schema diya ho.

Lab mein Widget CRD banaya, phir ek Widget custom resource banaya, aur woh store ho gaya. kubectl get widget se woh nazar bhi aaya. Lekin ek ahem sach, sirf CRD banane se kuch hota nahi hai. Koi controller nahi tha jo Widget ko parh kar asal kaam kare, is liye reconcile bhi nahi hua. CRD sirf kagaz hai, kaam karne wala controller alag se aata hai.

## YAML
```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: widgets.example.com
spec:
  group: example.com
  scope: Namespaced
  names:
    plural: widgets
    singular: widget
    kind: Widget
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              size:
                type: integer
---
apiVersion: example.com/v1
kind: Widget
metadata:
  name: mera-widget
spec:
  size: 3
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl apply -f crd.yaml
kubectl apply -f widget.yaml
kubectl get widgets
kubectl describe widget mera-widget
```
Exact captured result: CRD bana, custom resource store hua, controller na hone ki wajah se reconcile nahi hua.

## Notes
Asal capture: Widget CRD bana, custom resource stored, controller nahi to reconcile nahi hota.
