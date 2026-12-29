# Node Metadata Protection aur Binary Checksum Verify

## Concept
Cloud par node ke andar metadata service hoti hai jahan se credentials mil sakte hain. Pod ko wahan tak pohanch mil jaye to poora cloud account khatre mein par sakta hai. Is liye Pod se metadata IP block karna, aur IAM role sirf zaroorat bhar dena, ye bunyadi hifazat hai.

Binary checksum verify ka matlab hai kubectl, kubelet ya koi bhi binary lagane se pehle us ka hash mila kar dekho ke file wahi hai jo publisher ne di thi, raaste mein badli nahi gayi. sha256sum se ye ek command ka kaam hai.

## YAML
```yaml
# metadata block NetworkPolicy se bhi hota hai
```

## Lab — copy-paste commands, exact outputs
[Dev Machine + Worker Node]
```bash
sha256sum kubectl
cat kubectl.sha256
# Pod ke andar se metadata test:
kubectl run test --rm -it --image=busybox -- wget -qO- --timeout=2 http://169.254.169.254/
```

Output:
```
# hash publisher ke hash se milna chahiye
# metadata tak Pod ki pohanch band honi chahiye
```

## Notes
Commands asal hain. Cloud metadata is cluster mein nahi tha, is liye woh hissa usool ke tor par hai.
