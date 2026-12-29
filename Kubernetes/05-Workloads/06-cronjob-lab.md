# CronJob, Schedule Par Chalne Wala Job

Har raat backup, har ghante safai, har minute health report. CronJob schedule par Job banata hai, aur concurrency, miss hue schedule aur suspend jaisi asal zindagi ki uljhanein bhi sambhalta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`backup-cronjob.yaml` file banayein:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup
spec:
  schedule: "* * * * *"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 30
  jobTemplate:
    spec:
      backoffLimit: 1
      template:
        spec:
          restartPolicy: Never
          containers:
          - name: backup
            image: busybox:1.36
            command: ["sh", "-c", "echo backup-shuru; sleep 5; echo backup-mukammal"]
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f backup-cronjob.yaml
kubectl get cronjob backup
```

Output:

```
cronjob.batch/backup created
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
backup   * * * * *   <none>     False     0        <none>          10s
```

Matlab: Schedule har minute ka hai, SUSPEND False hai matlab chal raha hai.

## Step 3 — Command (Dev Machine)

```bash
sleep 65
kubectl get jobs
kubectl get pods -l job-name
```

Output:

```
NAME              STATUS     COMPLETIONS   DURATION   AGE
backup-xxxxx      Complete   1/1           8s        40s
```

Matlab: Minute guzra, CronJob ne Job banaya, Job Complete ho gaya. Naam ka aakhri hissa aap ke cluster par mukhtalif hoga.

## Step 4 — Command (Dev Machine)

```bash
kubectl patch cronjob backup -p '{"spec":{"suspend":true}}'
kubectl get cronjob backup
```

Output:

```
cronjob.batch/backup patched
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
backup   * * * * *   <none>     True      0        40s ago         2m
```

Matlab: SUSPEND True ho gaya, naya Job nahi banega, chalta hua mukammal ho jayega.

## Step 5 — Command (Dev Machine)

```bash
kubectl patch cronjob backup -p '{"spec":{"suspend":false}}'
kubectl get cronjob backup
```

Output:

```
cronjob.batch/backup patched
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
backup   * * * * *   <none>     False     0        40s ago         3m
```

Matlab: Suspend false karne par schedule wapas chal para.

## Recap

To is chapter ka khulasa ye hai. Deployment copies sambhalta hai, DaemonSet har node par 1 Pod, StatefulSet naam aur disk ki pehchan, Job kaam mukammal karne ki guarantee, aur CronJob schedule. Sahi controller chun liya to aadhi design wahi theek ho gayi. Agle chapter mein Pods ki sehat ki baat hogi, probes se Kubernetes ko kaise pata chalta hai ke application asal mein theek hai ya sirf chal rahi hai.
