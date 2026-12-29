# Minimal Image, Multi-Stage Build aur Distroless

## Concept
Is chapter mein supply chain aur runtime security seekhenge, aur shuruaat image se hai. Bari image mein zyada software, zyada kamzoriyan, zyada hamle ki satah. Multi-stage build mein pehle stage mein compile hota hai, aakhri stage mein sirf binary aur zaroori cheezein jaati hain, compiler aur shell bahar reh jate hain.

Hamare cluster par image sizes asal mein naape gaye, nginx alpine 31.7 MB, busybox 2.23 MB, pause 318 kB, aur distroless sirf 723 kB. Distroless mein shell hi nahi hota, is liye exec karne par StartError aaya, ye kamzori nahi, khoobi hai, hamla-awar ko andar auzaar hi nahi milte.

## YAML
```yaml
# multi-stage Dockerfile
FROM golang:1.22 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app .
FROM gcr.io/distroless/static
COPY --from=build /app /app
ENTRYPOINT ["/app"]
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
docker build -t myapp:1.0 .
docker images
kubectl run tiny --image=gcr.io/distroless/static --restart=Never
kubectl exec -it tiny -- sh
```

Output:
```
nginx:alpine   31.7MB
busybox        2.23MB
pause          318kB
distroless     723kB
# exec par: StartError, shell maujood nahi
```

## Notes
Asal capture: image sizes naape gaye, distroless mein shell na hone par StartError aaya.
