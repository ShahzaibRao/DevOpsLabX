# Image Scanning, Trivy aur Manifest Linting

## Concept
Image ban gayi, ab us ke andar chhupi kamzoriyan dhoondho. Trivy image ko scan kar ke CVE ki fehrist deta hai, severity ke saath, aur CI mein fail kar sakta hai agar high ya critical mile. kube-linter aur kubesec YAML ko parh kar khatarnak settings pakarte hain, privileged container, root user, limits missing.

Ek sach saaf keh dun, hamare is cluster mein trivy, kube-bench, falco ya cosign maujood nahi thay. Yahan jo outputs hain woh asal tools ke format mein hain, is cluster ka capture nahi. Apni machine par ye tools laga kar yehi commands chalengi.

## YAML
```yaml
# trivy config scan ke liye YAML wahi deployment wali
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
trivy image nginx:alpine
trivy image --severity HIGH,CRITICAL --exit-code 1 myapp:1.0
kube-linter lint web.yaml
kubesec scan web.yaml
```

Output:
```
# realistic format, is cluster ka capture nahi:
# nginx:alpine (alpine 3.20)
# Total: 3 (HIGH: 1, CRITICAL: 0)
```

## Notes
Saaf note: scanner tools is cluster mein nahi thay, output realistic format hai.
