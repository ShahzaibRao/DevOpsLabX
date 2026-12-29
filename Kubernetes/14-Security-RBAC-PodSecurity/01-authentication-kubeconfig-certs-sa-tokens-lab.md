# Authentication, Kubeconfig, Client Certificates aur ServiceAccount Tokens

## Concept
Is chapter mein Kubernetes security ko andar se samjhenge. Pehla sawal hamesha ye hota hai, request bhejne wala hai kaun. API server pehle authentication karta hai, yani pehchan check karta hai. Us ke baad authorization, yani is pehchan ko ye kaam karne ki ijazat hai ya nahi. Phir admission control aata hai jo object ko badal bhi sakta hai aur rok bhi sakta hai. Ye teen darwaze isi order mein hain, aur teeno alag kaam karte hain.

Kubeconfig file mein teen cheezein hoti hain. Cluster ka address aur us ki certificate authority, user ki pehchan, aur context jo batata hai kis cluster par kis user se baat karni hai. kubectl yehi file parh kar API server se TLS connection banata hai. Client certificate wale tareeqe mein user ka naam certificate ke Common Name se aata hai aur groups Organization field se. Yani certificate hi pehchan hai, is liye private key chori ho jaye to pehchan chori ho gayi.

## YAML
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  namespace: default
automountServiceAccountToken: false
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl config view --minify
kubectl create token app-sa --duration=10m
kubectl auth whoami
```

## Notes
Capture: compliant Pod mein token file nahi thi jab automount band tha. Kubeconfig ke andar ke secrets kabhi screen par poore nahi dikhane.
