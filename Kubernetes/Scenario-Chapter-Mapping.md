# Kubesimplify Scenario Books → DevOpsLabX 17 Chapters Mapping

Ye mapping DevOpsLabX Kubernetes series ke 17 chapters ko Kubesimplify ki teen free scenario books se jorti hai, taake har chapter ke saath exam-style practice scenarios mil jayen.

## Free books download
Teeno books free hain (Gumroad pay-what-you-want, price mein 0 likh kar download):
- CKA Scenarios (38 scenarios, Kubernetes v1.37, 129 pages): https://saiyampathak.gumroad.com/l/cka
- CKS Scenarios (31 problems, Kubernetes v1.37, 97 pages): https://saiyampathak.gumroad.com/l/cksbook
- CNPE Scenarios and Solutions (27 scenarios, 178 pages): https://saiyampathak.gumroad.com/l/cnpe
- Saari free resources: https://kubesimplify.com/resources

Books ki PDFs yahan upload nahi ki gayi hain, wo author ki copyright hain. Upar wale links se free download karo. Neeche sirf scenario numbers/titles mapping ke liye hain.

## Chapter-wise mapping (exact scenario numbers/titles)

### Chapter 01 — Pod Fundamentals (ho chuka)
- CKA 02 "Create a Pod and extract its image", 03 "Init container", 04 "Multi-container Pod and native sidecar", 19 "Save logs from the right container".
- Use: sirf revision/interview practice. Video dobara nahi banana.

### Chapter 02 — Resource Management (ho chuka)
- CKA 08 "Highest memory consumption", 32 "Probes, resource admission, and scheduling" (resource wala hissa).
- CNPE Chapter 5 "Right-size Three Services with OpenCost" (cost/right-sizing angle).
- Use: interview practice, OOM/throttling revision.

### Chapter 03 — Scheduling (ho chuka)
- CKA 05 "Labels and node selectors", 06 "Assign a Pod directly to a node", 07 "Static Pods", 09 "Scheduling with Pod affinity", 23 "Cordon, drain and uncordon a worker", 32 (scheduling hissa).
- Use: revision. Static Pod, affinity, cordon/drain hum pehle hi cover kar chuke hain.

### Chapter 04 — Deployments & Scaling (chal raha hai)
- CKA 12 "Create a Deployment", 13 "Update a Deployment image", 14 "Record and roll back a Deployment", 31 "Horizontal Pod autoscaling".
- CNPE Chapter 3 "Autoscale a Frontend with HorizontalPodAutoscaler", Chapter 7 "Roll out media-proxy with a Weighted Canary", Chapter 8 "Blue/Green Release with a Manual Promotion Gate", Chapter 26 "Automated Canary Analysis with Flagger".
- Use: Rolling Updates aur History/Undo ke break hisse; canary/blue-green mein progressive delivery ka idea, lekin hamara lab primitives se hi rahega.

### Chapter 05 — Workloads beyond Deployment
- CKA 16 "Run one Pod on each node" (DaemonSet).
- Note: teeno books mein StatefulSet/Job/CronJob ka alag numbered scenario nahi hai — ye topics hamare apne capture/labs se hi rahenge.
- Use: DaemonSet tolerations ka exam-style break task.

### Chapter 06 — Health, Probes & Lifecycle
- CKA 32 "Probes, resource admission, and scheduling" (probes hissa).
- CKS 13 "Keep an HTTP server working with a read-only root" (lifecycle/filesystem angle, primary Chapter 14).
- Use: liveness restart loop vs readiness endpoints wala farq scenario bana kar dikhana.

### Chapter 07 — Services & DNS
- CKA 15 "Expose a Deployment with Services", 35 "Troubleshoot Services and CoreDNS".
- CNPE Chapter 19 "Unblock metrics-portal without Editing Deployments" (Service/endpoint troubleshooting angle, primary Chapter 16).
- Use: selector mismatch, endpoints empty, DNS cross-namespace — troubleshooting flow.

### Chapter 08 — Resource Governance
- CNPE Chapter 1 "Cap Pods and CPU Defaults for squad-nebula", Chapter 5 "Right-size Three Services with OpenCost".
- CKA 32 (resource admission hissa).
- Use: quota reject error parhna, LimitRange defaults, HPA ke saath quota interaction.

### Chapter 09 — Storage
- CKA 17 "Keep a file when a Pod is replaced", 18 "Share a volume between three containers", 25 "Grow a volume without losing its file", 36 "Static local PV and reclaim policy".
- CNPE Chapter 2 "Create pg-storage and cdn-cache PVCs".
- Use: reclaim policy Retain vs Delete ka live proof, volume expansion, WaitForFirstConsumer Pending wajah.

### Chapter 10 — Configuration & Secrets
- CKA 26 "Use a ConfigMap and a Secret in a Pod".
- CKS 11 "Give a Pod a Secret without an API token", 23 "Service accounts and tokens", 25 "Encrypt Secrets at rest".
- Use: env vs volume update, subPath trap, SA token hygiene, etcd encryption verify.

### Chapter 11 — NetworkPolicy
- CKA 21 "Allow one group of Pods to reach a backend".
- CKS 01 "Deny outgoing traffic from a namespace", 02 "Allow two clients to reach an API", 21 "Protect node metadata endpoints", 29 "Pod-to-pod encryption".
- CNPE Chapter 4 "Isolate a Tenant with NetworkPolicies", Chapter 24 "Lock Down East-West Traffic with Istio AuthorizationPolicy", Chapter 27 "mTLS-Identity Authorization with Linkerd".
- Use: default deny ke baad allowed aur denied dono traffic prove karna (Calico/Cilium enforcement), egress DNS allow.

### Chapter 12 — Ingress & Gateway API
- CKA 33 "Gateway API and HTTPRoute", 34 "Ingress and TLS".
- CKS 20 "Serve an Ingress with trusted TLS".
- CNPE Chapter 24 (Istio traffic angle, primary Chapter 11).
- Use: HTTPRoute host/path, TLS, Ingress se Gateway migration angle, ReferenceGrant cross-namespace.

### Chapter 13 — Cluster Architecture & Lifecycle
- CKA 01 "Create a Kubernetes cluster using kubeadm", 10 "Kubernetes upgrade", 27 "Highly available control plane", 37 "Repair the API server and inspect extension interfaces".
- CKS 07 "Upgrade the cluster one node at a time", 08 "Fix three findings from kube-bench", 09 "Container runtimes", 18 "Find and disable the service listening on port 9999", 22 "Verify a platform binary", 24 "Secure the kubelet on a worker", 31 "Host hardening".
- Use: ye chapter sab se zyada CKA book se faida uthayega — install, upgrade order, HA, cert expiry, kubelet hardening. (etcd backup/restore CKA 11 bhi yahin, neeche dekho.)
- CKA 11 "etcd backup and restore" — snapshot se object wapas, same UID verify.

### Chapter 14 — Security: RBAC & Pod Security
- CKA 22 "Give two ServiceAccounts different permissions", 24 "Run a Pod with a specific ServiceAccount".
- CKS 03 "Apply an AppArmor profile to a Pod", 04 "Give Sam only the permissions he needs", 12 "Enforce the Restricted Pod Security Standard", 13 "Keep an HTTP server working with a read-only root", 14 "Repair a privileged Deployment", 17 "Attach a seccomp profile and test what it blocks", 19 "Fix a Pod manifest with Kubesec", 23 "Service accounts and tokens".
- CNPE Chapter 20 "Give a CI Bot Least-Privilege RBAC", Chapter 21 "Warn on Baseline PSS across Fleet Namespaces".
- Use: auth can-i yes/no dono prove, PSA restricted reject, securityContext compliant Pod, AppArmor/seccomp host proof.

### Chapter 15 — Helm, Kustomize, CRD, Operators
- CKA 28 "Install and configure a component using Helm", 29 "Apply a Kustomize overlay", 30 "CRDs and an operator".
- CNPE Chapter 6 "GitOps-Install podinfo with Argo CD", Chapter 9 "Offer a deploy-kit WorkflowTemplate", Chapter 10 "Add a ready-check Step to release-checker", Chapter 11 "Finish compile-release with a kubectl-apply Task", Chapter 12 "Trigger a Tekton Pipeline from a Webhook", Chapter 13 "Ship a FeatureFlag CRD for the Platform API", Chapter 14 "Patch an XWebApp Composition in Crossplane v2", Chapter 15 "Expose a Namespaced Platform API with Crossplane v2".
- Use: Helm rollback, Kustomize overlay, CRD ke saath controller ka farq, GitOps intro.

### Chapter 16 — Troubleshooting & Observability
- CKA 19 "Save logs from the right container", 20 "Find out why a worker is NotReady", 35 "Troubleshoot Services and CoreDNS", 37 "Repair the API server and inspect extension interfaces", 38 "Troubleshoot a broken application from events to endpoints".
- CKS 06 "Audit Deployment changes without logging Secret values", 18 "Find and disable the service listening on port 9999", 30 "Incident investigation".
- CNPE Chapter 16 "Configure PromLab and Build coral-dashboard", Chapter 17 "Alert when HTTP Error Rate Spikes", Chapter 18 "Enable span-switch Tracing and Export the Exception", Chapter 19 "Unblock metrics-portal without Editing Deployments".
- Use: har troubleshooting topic ek scenario ki shakal mein — symptom, evidence, fix, verify.

### Chapter 17 — Supply Chain & Runtime Security
- CKS 05 "Find the Pods that use a vulnerable image", 06 "Audit Deployment changes without logging Secret values", 10 "Identify a terminal-backed shell with Falco", 15 "Fix the image and the Deployment", 16 "Allow or deny a Pod image with ImagePolicyWebhook", 22 "Verify a platform binary", 26 "SBOM and a release decision", 27 "Sign and validate an artefact", 28 "Admission for permitted registries", 29 "Pod-to-pod encryption", 30 "Incident investigation".
- CNPE Chapter 22 "Reject Floating Image Tags with Gatekeeper", Chapter 23 "Gate Workloads with Kyverno Cosign Keyless Verify", Chapter 25 "Fail the Pipeline when an Image has CRITICAL CVEs".
- Use: image scan, SBOM/sign verify, admission policy, Falco alert se malicious process contain karna.

## Coverage check
- CKA 01–38: saare mapped hain.
- CKS 01–31: saare mapped hain.
- CNPE Chapter 1–27: saare mapped hain.
- Gap jo books mein nahi: StatefulSet/Job/CronJob (Chapter 05), probes ki gehrai (Chapter 06 mein sirf CKA 32 ka hissa) — ye hamare apne capture se rahenge.

## Istemaal ka usool
1. Har aanay walay chapter (05–17) ki script/lab se pehle us chapter ke mapped scenarios parho, sirf idea lo, lab apne cluster par perform karo.
2. Book ki wording, solutions ya YAML copy nahi — apne outputs, apni story.
3. Series ke aakhir mein timed practice: CKA/CKS books ke aakhir mein timed practice sections hain, exam-style practice ke liye.
