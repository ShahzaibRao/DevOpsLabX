# Admission Control, Mutating aur Validating

## Concept
Authentication aur authorization ke baad teesra darwaza admission control hai. Request sahi pehchan ke saath aayi, permission bhi hai, lekin kya ye object banna bhi chahiye. Admission controllers yehi faisla karte hain. Kuch built in hote hain, jaise Pod Security admission, aur kuch webhook ke zariye bahar se lagaye jate hain.

Mutating admission object ko badal sakta hai, jaise default values lagana ya sidecar inject karna. Validating admission sirf haan ya na kehta hai, object ko badalta nahi. Order yaad rakhein, pehle mutating chalta hai, phir object validate hota hai, phir validating admission, aur tab ja kar object etcd mein save hota hai.

## YAML
```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: no-latest-tag
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      operations: ["CREATE"]
      resources: ["pods"]
  validations:
  - expression: "!object.spec.containers.exists(c, c.image.endsWith(':latest'))"
    message: "latest tag allowed nahi hai"
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl apply -f policy.yaml
kubectl get validatingadmissionpolicies
```

## Notes
Asal capture: PSA admission ne restricted namespace mein privileged aur plain Pod dono reject kiye, exact violations ke saath.
