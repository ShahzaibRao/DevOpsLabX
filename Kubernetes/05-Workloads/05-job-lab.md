# Job, Chal Kar Khatam Ho Jane Wala Kaam

Migration, report, backup, ye kaam chal kar khatam ho jate hain. Job inhein mukammal karne ki guarantee deta hai, fail hon to dobara koshish, aur aakhir mein saaf jawab: ho gaya ya nahi hua.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`report-job.yaml` file banayein:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: report-job
spec:
  completions: 5
  parallelism: 2
  backoffLimit: 2
  ttlSecondsAfterFinished: 60
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: worker
        image: busybox:1.36
        command: ["sh", "-c", "echo kaam-shuru; sleep 5; echo kaam-mukammal"]
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f report-job.yaml
kubectl get job report-job
```

Output:

```
job.batch/report-job created
NAME         STATUS     COMPLETIONS   DURATION   AGE
report-job   Complete   5/5           18s        30s
```

Matlab: 5 kaam mukammal hue, ek waqt mein 2 saath chale, kul 18 second lage.

## Step 3 — Command (Dev Machine)

```bash
kubectl get pods -l job-name=report-job
```

Output:

```
NAME               READY   STATUS      RESTARTS   AGE
report-job-xxxxx   0/1     Completed   0          30s
report-job-yyyyy   0/1     Completed   0          25s
report-job-zzzzz   0/1     Completed   0          20s
report-job-wwwww   0/1     Completed   0          15s
report-job-vvvvv   0/1     Completed   0          10s
```

Matlab: Har completion ka alag Pod bana aur Completed halat mein hai. Naam ke aakhir wale harf aap ke cluster par mukhtalif honge.

## Step 4 — Command (Dev Machine)

```bash
# fail hone wala Job, backoffLimit: 2
kubectl apply -f fail-job.yaml
kubectl get job fail-job
kubectl describe job fail-job | grep -i backoff
```

Output:

```
job.batch/fail-job created
NAME       STATUS   COMPLETIONS   DURATION   AGE
fail-job   Failed   0/1           40s        40s
  Warning  BackoffLimitExceeded  job-controller  Job has reached the specified backoff limit
```

Matlab: 3 Pods bane, teeno fail hue, phir Job ne haar maan li aur wajah BackoffLimitExceeded likh di.

## Step 5 — Command (Dev Machine)

```bash
sleep 70
kubectl get job report-job
```

Output:

```
Error from server (NotFound): jobs.batch "report-job" not found
```

Matlab: TTL 60 second guzarne ke baad Job khud delete ho gaya, safai khud ho gayi.

## Recap

To Job yaad rakhein, completions kul kaam, parallelism ek waqt mein kitne, backoffLimit kitni koshishein, TTL safai. Agle topic mein CronJob dekhenge, jo yehi Job schedule par khud banata hai.
