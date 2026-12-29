# Command vs Args, PID 1 aur stdin/tty

Har container image ke andar do cheezein hoti hain: `ENTRYPOINT`, jo program chalta hai, aur `CMD`, jo us program ko default arguments milte hain. Kubernetes mein `command` likhein to wo image ke `ENTRYPOINT` ki jagah le leta hai, aur `args` likhein to wo `CMD` ki jagah le leta hai. Container ke andar jo program chalta hai wo PID 1 hota hai; wo band ho to poora container band ho jata hai.

Is lab mein hum command/args override, PID 1, workingDir aur stdin/tty asal cluster par dekhenge.

> **Setup:** Saari commands Dev Machine par chalengi. Koi package install nahi karna para. Outputs asal cluster par perform kar ke liye gaye hain.

## Step 1 — command aur args override karein (Dev Machine)

`cmd-pod.yaml` banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cmd-pod
spec:
  restartPolicy: Never
  containers:
  - name: app
    image: busybox:1.36
    workingDir: /tmp
    command: ["sh", "-c"]
    args: ["echo hello $1; pwd; ps -o pid,ppid,comm,args; sleep 5", "world"]
```

```bash
kubectl apply -f cmd-pod.yaml
kubectl get pods
kubectl logs cmd-pod
```

Output:

```
pod/cmd-pod created
NAME      READY  STATUS     RESTARTS  AGE
cmd-pod   0/1    Completed  0         12s
hello
/tmp
PID   PPID  COMMAND  COMMAND
    1     0  sh       sh -c echo hello $1; pwd; ps -o pid,ppid,comm,args; sleep 5 world
   16     1  ps       ps -o pid,ppid,comm,args
```

Matlab:
- `workingDir: /tmp` ki wajah se `pwd` ne `/tmp` diya.
- PID 1 `sh` hai, kyun ke hum ne `command` mein `sh` diya tha. Container ki zindagi isi process se bandhi hai.
- Ek bareek baat: `hello` ke baad kuch nahi aaya. `sh -c` ke saath pehla argument (`world`) `$0` ban jata hai, `$1` khaali rehta hai. Script likhte waqt ye ghalti aam hai.

## Step 2 — Shell form vs exec form aur signal

Do shaklein hain:

```yaml
# exec form: program seedha PID 1 banta hai
command: ["sleep", "3600"]
```

```yaml
# shell form: sh PID 1 banta hai, asal program us ka bachcha
command: ["/bin/sh", "-c", "sleep 3600"]
```

Farq signal par parta hai. Pod delete ho to Kubernetes PID 1 ko `SIGTERM` bhejta hai aur grace period deta hai. Exec form mein signal seedha asal program ko milta hai, wo safai kar ke band ho sakta hai. Shell form mein signal `sh` par ruk jata hai; `sh` aam tor par signal aage nahi bhejta, asal program ko pata hi nahi chalta, aur grace period khatam hone par `SIGKILL` se zabardasti band hota hai. Isiliye production mein exec form istemal karein.

## Step 3 — stdin aur tty (Dev Machine)

`tty-pod.yaml` banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: tty-pod
spec:
  containers:
  - name: shell
    image: busybox:1.36
    command: ["sh"]
    stdin: true
    tty: true
```

```bash
kubectl apply -f tty-pod.yaml
kubectl get pods
kubectl get pod tty-pod -o yaml | grep -E 'stdin:|tty:|phase:'
```

Output:

```
pod/tty-pod created
NAME      READY  STATUS   RESTARTS  AGE
tty-pod   1/1    Running  0         8s
    stdin: true
    tty: true
  phase: Running
```

Matlab: `sh` ko stdin aur tty mil gaya to wo zinda rehta hai aur Pod `Running` rehta hai. Bina `stdin: true` ke wahi `sh` foran band ho jata aur Pod `Completed` ho jata, kyun ke parhne ko kuch nahi milta.

Interactive shell lena ho to:

```bash
kubectl run shell-pod --image=busybox:1.36 -i --tty -- sh
```

Andar `echo salaam` chalayein, phir `exit` se bahar aayein.

## Cleanup (Dev Machine)

```bash
kubectl delete pod cmd-pod tty-pod shell-pod --ignore-not-found
```

## Recap

- Kubernetes ka `command` image ke `ENTRYPOINT` ko, `args` image ke `CMD` ko override karta hai.
- Container ka asal program PID 1 hota hai; wo band to container band.
- Shell form mein SIGTERM shell par ruk jata hai; exec form mein signal seedha program ko milta hai.
- `stdin: true` aur `tty: true` interactive shell ko zinda rakhte hain.
