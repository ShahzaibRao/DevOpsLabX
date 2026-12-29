# Chapter 01 — Pod Fundamentals

Kubernetes mein jo kuch bhi chalta hai, wo Pod ke andar chalta hai. Deployment ho, Job ho, DaemonSet ho, aakhir mein sab Pod hi banate hain. Is chapter mein hum Pod ko andar se samjhenge: network namespace, pause container, ports ka myth, labels, command/args, environment variables, init containers, multi-container patterns aur Pod lifecycle. Har lab asal cluster par perform kar ke likhi gayi hai, exact commands aur exact outputs ke saath, aur har step par likha hai ke command kis machine par chalegi: Dev Machine, Worker Node ya Control Plane. Aap commands copy-paste kar ke khud perform kar sakte hain; IP, ID aur PID aap ke cluster par mukhtalif honge.

## Labs

1. [Pod Kya Hai, Pehla Pod Andar Se](01-pod-kya-hai-lab.md) — pehla Pod, us ka IP aur node, container ke andar `ip addr`, worker node par `crictl ps`, pause container, aur `/proc/<pid>/ns/net` se shared network namespace ka saboot. Aakhir mein Pod delete kar ke ephemeral fitrat.
2. [Container Ports: containerPort Sirf Elaan Hai](02-container-ports-lab.md) — ghalat port declare kar ke bhi Pod chal jata hai, asal port par jawab aur declare kiye hue par connection refused, ek Pod ke do containers ka port clash, aur `hostPort`.
3. [Labels, Selectors, Annotations aur Namespaces](03-labels-selectors-namespaces-lab.md) — selector se Pods dhoondhna, `app=weeb` wali ghalti se Pod ka gayab hona, namespace banana aur delete karne ka asar.
4. [Command vs Args, PID 1 aur stdin/tty](04-command-args-lab.md) — ENTRYPOINT/CMD override, workingDir, shell form vs exec form aur SIGTERM, stdin/tty se shell zinda rakhna.
5. [Environment Variables aur Downward API](05-env-vars-lab.md) — dependent env `$(VAR)`, downward API se Pod ka naam aur IP, `/proc/1/environ` ka saboot, chalte Pod ka env badalne par asal error.
6. [Init Containers: Tayyari Pehle, Application Baad Mein](06-init-containers-lab.md) — tartib, shared volume se file ka safar, describe mein exit code 0, failing init par `Init:Error` / `Init:CrashLoopBackOff`.
7. [Multi-Container Patterns: Sidecar, Ambassador, Adapter](07-multi-container-patterns-lab.md) — log sidecar shared volume ke saath, sidecar se `localhost` par nginx ka jawab, native sidecar jo app ke baad khud band ho jata hai.
8. [Pod Lifecycle, restartPolicy aur CrashLoopBackOff](08-pod-lifecycle-lab.md) — phases vs STATUS, backoff, describe se exit code aur events, `kubectl logs --previous`, Never/OnFailure, worker node par exited containers.

## Setup

- Cluster: 1 control plane aur 2 worker nodes.
- `kubectl` Dev Machine par configured hai; worker node wale steps ke liye us node par SSH karna hota hai jahan Pod chal raha ho (`kubectl get pods -o wide` ke `NODE` column se pata chalta hai).
- `crictl` worker nodes par maujood hai. Koi package install nahi karna para.

## Purani files

Is folder mein pehle se maujood files bhi hain, wo apni jagah barqarar hain:

- `1.1 Demystifying_Kubernetes_Pods.md`
- `1.2 K8s_Ports__Myth_vs.md`
- `2.1 Kubernetes_Init_Containers.md`
- `2.2 Kubernetes_Pod_Passwords.md`

Nayi labs inhi mozuaat ko asal cluster ke outputs ke saath gehraai se perform kar ke dikhati hain.
