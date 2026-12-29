# Network Observability, Metrics, Flow Logs aur Tracing

## Concept
Ek Pod ka masla packet se mil gaya, lekin poore cluster mein kaun kis se baat kar raha hai, ye flow logs batate hain. Cilium ke Hubble jaise tools har flow ka record rakhte hain, source, destination, verdict, policy ne roka ya jaane diya. NetworkPolicy ka masla wahan ek line mein nazar aa jata hai.

Metrics dusri aankh hai, Prometheus se request rate, error rate aur latency ke graph bante hain, aur tracing ek request ka poora safar service se service tak dikhati hai. Teenon mil kar observability banti hai, logs, metrics, traces.

## YAML
```yaml
# Hubble ke liye Cilium CNI chahiye
# hubble observe --namespace default
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
hubble observe --verdict DROPPED
hubble observe --from-pod default/web
kubectl top pods -A
# Prometheus mein: rate(http_requests_total[5m])
```

Output:
```
# hubble output format (realistic, is cluster ka capture nahi):
# default/web -> default/db:5432 FORWARDED
# default/web -> kube-system/coredns:53 DROPPED (policy)
```

## Notes
Saaf note: Hubble/tracing is cluster mein nahi tha, output realistic format hai, capture ka dawa nahi.
