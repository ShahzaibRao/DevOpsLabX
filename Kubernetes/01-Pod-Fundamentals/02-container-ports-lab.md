# Container Ports: containerPort Sirf Elaan Hai

Aksar log samajhte hain ke `containerPort` likhne se port khul jata hai, jaise Docker mein `-p` lagane se port publish ho jata tha. Kubernetes mein aisa bilkul nahi hai. `containerPort` sirf ek declaration hai: aap Kubernetes ko bata rahe hain ke mera container is port par sun raha hai. Kubernetes is elaan ko note kar leta hai, lekin port kholta nahi, band nahi karta, aur check bhi nahi karta ke sach mein wahan koi sun raha hai ya nahi. Port asal mein application ke andar khulta hai, jab process khud listen karta hai.

Is lab mein hum ye baat teen tajurbon se sabit karenge, phir `hostPort` dekhenge jo asal mein kuch karta hai.

> **Setup:** `kubectl` Dev Machine par, `curl` worker node par istemal hoga. Koi package install nahi karna para. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP mukhtalif hoga.

## Tajurba 1 — Ghalat port declare karein, Pod phir bhi chalega (Dev Machine)

`wrong-port.yaml` banayein. Nginx asal mein port 80 par sunta hai, lekin hum jaan kar `containerPort: 8080` declare karte hain:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wrong-port
  labels:
    app: web
spec:
  containers:
  - name: web
    image: nginx:alpine
    ports:
    - containerPort: 8080
```

```bash
kubectl apply -f wrong-port.yaml
kubectl get pods -o wide
```

Output:

```
pod/wrong-port created
NAME         READY  STATUS   RESTARTS  AGE  IP          NODE     NOMINATED NODE  READINESS GATES
wrong-port   1/1    Running  0         11s  10.244.2.3  node-02  <none>          <none>
```

Matlab: Pod `Running` hai, koi error nahi, koi warning nahi. Kubernetes ne hamari ghalat declaration khushi se qabool kar li.

## Tajurba 2 — Asal port par jawab, declare kiye hue port par refused (Worker Node)

Kisi worker node se Pod ke IP par curl karein. Pehle asal port 80:

```bash
curl -sI --connect-timeout 3 http://10.244.2.3:80
```

Output:

```
HTTP/1.1 200 OK
Server: nginx/1.31.11
Content-Type: text/html
Content-Length: 896
Connection: keep-alive
Accept-Ranges: bytes
```

Ab declare kiya hua port 8080:

```bash
curl -v --connect-timeout 3 http://10.244.2.3:8080
```

Output:

```
*   Trying 10.244.2.3:8080...
* connect to 10.244.2.3 port 8080 from 10.244.1.0 port 47218 failed: Connection refused
curl: (7) Failed to connect to 10.244.2.3 port 8080 after 0 ms: Couldn't connect to server
```

Matlab: declaration jhooti thi aur Kubernetes ko koi farq nahi para. Jo process jis port par listen kare, wahi port Pod ke IP par khula hota hai. `containerPort` na namespace mein kuch badalta hai, na koi rule lagata hai. Ye sirf metadata hai: documentation ke kaam aata hai, port ko naam (`name: http`) de kar Service us naam se port dhoondh sakti hai, lekin khud kuch karta nahi. Aur khatra ye hai ke ghalat declare kar dein to Pod chal jayega, lekin jo cheez is declaration par bharosa kare gi wo toot jayegi.

## Tajurba 3 — Ek Pod ke do containers ek hi port par nahi sun sakte (Dev Machine)

`port-clash.yaml` banayein, do nginx containers, dono port 80:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: port-clash
spec:
  containers:
  - name: first
    image: nginx:alpine
    ports:
    - containerPort: 80
  - name: second
    image: nginx:alpine
    ports:
    - containerPort: 80
```

```bash
kubectl apply -f port-clash.yaml
kubectl get pods -o wide
```

Output:

```
Warning: spec.containers[1].ports[0].containerPort: duplicate port definition with spec.containers[0].ports[0].containerPort
pod/port-clash created
NAME         READY  STATUS             RESTARTS      AGE  IP          NODE     NOMINATED NODE  READINESS GATES
port-clash   1/2    CrashLoopBackOff   2 (19s ago)   72s  10.244.1.3  node-01  <none>          <none>
```

Doosre container ke logs dekhein (Dev Machine):

```bash
kubectl logs port-clash -c second
```

Output mein ye lines aayengi:

```
bind() to 0.0.0.0:80 failed (98: Address in use)
[emerg] still could not bind()
```

Matlab: dono containers ek hi network namespace share karte hain, ek hi port space hai, aur ek port par do process nahi sun sakte. Ye design ki majboori hai, Kubernetes ki pabandi nahi. Pod ke andar containers ke port alag alag rakhne parte hain.

## hostPort — jo asal mein kuch karta hai (Dev Machine + Worker Node)

`hostport-pod.yaml` banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostport-pod
  labels:
    app: web
spec:
  containers:
  - name: web
    image: nginx:alpine
    ports:
    - containerPort: 80
      hostPort: 8081
```

```bash
kubectl apply -f hostport-pod.yaml
kubectl get pods -o wide
```

Pod jis worker node par jaye, us node ke IP par port 8081 bandh jata hai. Doosre worker node se us node ke IP par curl karein:

```bash
curl -sI http://172.16.0.4:8081
```

Output:

```
HTTP/1.1 200 OK
Server: nginx/1.31.11
Content-Length: 896
```

Matlab: `hostPort` node ka asal port bandhta hai, lekin qeemat ye hai ke ek node par us hostPort ke saath sirf ek hi Pod chal sakta hai, doosra Pod us node par schedule hi nahi hoga. Production mein hostPort bohat kam istemal hota hai; aam tor par Service aur Ingress ye kaam karte hain.

## Cleanup (Dev Machine)

```bash
kubectl delete pod wrong-port port-clash hostport-pod
```

## Recap

- `containerPort` port kholta nahi hai, sirf elaan hai; ghalat declare karein to bhi Pod chal jata hai.
- Port asal mein application process ke listen karne se khulta hai.
- Ek Pod ke do containers ek hi port par nahi sun sakte, kyun ke network namespace ek hai.
- `hostPort` node ka asal port hai, qeemat ke saath: ek node, ek Pod.
