# SBOM, Cosign Sign/Verify aur Permitted Registries

## Concept
SBOM yani software bill of materials, image ke andar har package ki fehrist. Kal koi library mein kamzori nikle to SBOM se foran pata chalta hai kaun si images mutasir hain. Cosign image par dastakhat lagata hai, aur admission controller verify kar ke sirf dastakhat wali image chalne deta hai.

Permitted registries ka usool ye hai ke cluster sirf apni registry se image le, bahar ki ajnabi image andar na aaye. Ye teeno mil kar supply chain ki zanjeer banti hai, banaya kis ne, andar kya hai, badla to nahi.

## YAML
```yaml
# cosign keyless signing CI mein hoti hai
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
cosign sign myregistry/myapp:1.0
cosign verify myregistry/myapp:1.0
trivy image --format spdx-json -o sbom.json myapp:1.0
kubectl get pods -A -o jsonpath='{..image}'
```

Output:
```
# realistic format, is cluster ka capture nahi:
# Verification for myregistry/myapp:1.0 --
# The following checks were performed
```

## Notes
Saaf note: cosign is cluster mein nahi tha, output realistic format hai.
