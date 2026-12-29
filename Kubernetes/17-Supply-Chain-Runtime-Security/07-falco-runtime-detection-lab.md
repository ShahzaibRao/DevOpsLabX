# Falco Runtime Detection aur Attack Investigation

## Concept
Image saaf thi, policy bhi thi, phir bhi container ke andar kuch ajeeb ho raha hai, shell khul gaya, /etc/shadow parha gaya, ajnabi IP par connection gaya. Falco kernel ki satah par syscalls dekh kar aisi harkat par foran alert deta hai, ye runtime detection hai.

Falco DaemonSet ke tor par har node par chalta hai aur rules se batata hai kaun si harkat khatarnak hai. Investigation mein pehle alert ka Pod, phir us ke logs, phir network flow, tartib se saboot jama hota hai.

## YAML
```yaml
# Falco Helm se DaemonSet lagta hai
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
helm install falco falcosecurity/falco -n falco --create-namespace
kubectl logs -n falco -l app.kubernetes.io/name=falco -f
```

Output:
```
# realistic format, is cluster ka capture nahi:
# Warning Shell in container (user=root pod=web container=web)
```

## Notes
Saaf note: Falco is cluster mein nahi tha, output realistic format hai.
