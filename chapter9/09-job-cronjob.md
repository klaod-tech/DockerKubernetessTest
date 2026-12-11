# 09. 잡과 크론잡 (교재 9.7)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch09/ex15`

## 핵심 개념
- **잡(Job)**: 정해진 일을 한 번 끝까지 실행하고 종료하는 오브젝트. 실패하면 `backoffLimit`만큼 다시 시도한다.
- **크론잡(CronJob)**: 리눅스 crontab처럼 일정(`schedule`)마다 잡을 새로 만든다.
- 일정 형식: `분 시 일 월 요일`. `*/1 * * * *`는 1분마다.

---

## [명령 1] [server1] ex15 폴더

```bash
cd ~/work/ch09/
ls
mkdir ex15
cd ex15/
```

## [파일] [server1] \~/work/ch09/ex15/job-cronjob01.yml

```bash
vim job-cronjob01.yml
```

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: job-test01
spec:
  template:
    spec:
      containers:
      - name: nginx-test01
        image: nginx:1.25
        command: ["echo", "Hello, Kubernetes!"]
      restartPolicy: Never
  backoffLimit: 3
```

- `apiVersion: batch/v1`, `kind: Job`.
- `command`: 컨테이너가 nginx 대신 실행할 명령(`echo`로 글자만 출력).
- `restartPolicy: Never`: 끝나면 다시 띄우지 않는다(잡은 `Never`나 `OnFailure`만 쓸 수 있다).
- `backoffLimit: 3`: 실패하면 최대 3번 다시 시도한다.

## [명령 2] [server1] 실행과 확인

```bash
kubectl apply -f job-cronjob01.yml
kubectl get job
kubectl describe job job-test01
kubectl get pod
kubectl logs {job-test01-로 시작하는 파드 이름}
```

**▼ 출력값**
```text
NAME         COMPLETIONS   DURATION   AGE
job-test01   1/1           4s         10s
NAME               READY   STATUS      RESTARTS   AGE
job-test01-9tgtg   0/1     Completed   0          115s
Hello, Kubernetes!
```

## [명령 3] [server1] 정리

```bash
kubectl delete -f job-cronjob01.yml
kubectl get pod
kubectl get job
```

---

## [파일] [server1] \~/work/ch09/ex15/job-cronjob02.yml

```bash
vim job-cronjob02.yml
```

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: cronjob-test02
spec:
  schedule: "*/1 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: nginx-test02
            image: nginx:1.25
            command:
            - /bin/sh
            - -c
            - echo Hello Kubernetes!
          restartPolicy: Never
```

- `kind: CronJob`, `schedule: "*/1 * * * *"`: 1분마다 실행.
- `jobTemplate`: 매번 만들 잡의 설계도. 그 안의 `template`이 파드 설계도다.
- `command`를 `/bin/sh -c "echo ..."` 형태로 셸을 거쳐 실행한다.

## [명령 4] [server1] 실행

```bash
kubectl apply -f job-cronjob02.yml
kubectl get cronjob
kubectl describe cronjob cronjob-test02
```

- 처음에는 `Events: <none>`이다. 2분쯤 기다렸다가 [명령 5]를 한다.

## [명령 5] [server1] 2분 뒤 다시 확인

```bash
kubectl get cronjob
kubectl describe cronjob cronjob-test02
kubectl get pods
kubectl logs {cronjob-test02-로 시작하는 파드 이름 1}
kubectl logs {cronjob-test02-로 시작하는 파드 이름 2}
```

**▼ 출력값**
```text
NAME             SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
cronjob-test02   */1 * * * *   False     1        2s              2m1s
NAME                            READY   STATUS      RESTARTS   AGE
cronjob-test02-28331503-87xb2   0/1     Completed   0          85s
cronjob-test02-28331504-mbcxn   0/1     Completed   0          25s
Hello Kubernetes!
```

## [명령 6] [server1] 정리

```bash
kubectl delete -f job-cronjob02.yml
kubectl get cronjob
kubectl get pods
```

- 크론잡을 지우지 않으면 1분마다 파드가 계속 생긴다.

---
다음: [../chapter10/README.md](../chapter10/README.md)
