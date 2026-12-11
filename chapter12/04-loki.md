# 04. 로키로 쿠버네티스 로그 확인 (교재 12.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/app/loki/loki-stack-2.9.11/my-values.yaml`

## 핵심 개념
- **로키(Loki)**: 로그를 모아 저장하고 검색하게 해 주는 프로그램. 프로메테우스가 "숫자"를 모은다면 로키는 "로그 글자"를 모은다.
- **Promtail**: 노드마다 하나씩 떠서 그 노드의 파드 로그를 로키로 보내는 수집기.
- 구조(PLG): Promtail → Loki → Grafana. 그라파나는 02에서 설치한 것을 쓰므로 loki-stack에서는 끈다.
- 로그 검색 문법은 LogQL: `{pod="파드 이름"}`.

---

## [명령 1] [server1] 폴더 만들기 (12.4.2)

```bash
cd work/app/
ls
mkdir loki
ls
cd loki/
```

## [명령 2] [server1] 저장소 추가와 검색

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm search repo loki
```

**▼ 출력값**
```text
NAME                   CHART VERSION   APP VERSION   DESCRIPTION
grafana/loki           5.36.3          2.9.2         Helm chart for Grafana Loki in simple, scalable...
grafana/loki-stack     2.9.11          v2.6.1        Loki: like Prometheus, but for logs.
grafana/promtail       6.15.3          2.9.2         Promtail is an agent which ships the contents o...
```

- `grafana/loki-stack`을 쓴다.

## [명령 3] [server1] 차트 내려받기

```bash
helm pull grafana/loki-stack --version 2.9.11  # ★ 변경 (책: helm pull grafana/loki-stack)
ls
tar xvfz loki-stack-2.9.11.tgz
ls
mv loki-stack loki-stack-2.9.11
ls
cd loki-stack-2.9.11/
ls
cp values.yaml my-values.yaml
ls
```

- `--version 2.9.11`: 책과 같은 차트 버전을 받는다. 빼면 최신 차트가 받아져 파일·폴더 이름과 설정 줄 번호가 책과 달라진다.

## [명령 4] [server1] 설정 확인

```bash
vim my-values.yaml
```

## [파일] [server1] \~/work/app/loki/loki-stack-2.9.11/my-values.yaml (확인만, 요약)

```yaml
test_pod:
  enabled: true
loki:
  enabled: true
promtail:
  enabled: true
fluent-bit:
  enabled: false
grafana:
  enabled: false
prometheus:
  enabled: false
filebeat:
  enabled: false
logstash:
  enabled: false
```

- loki와 promtail만 `true`이고 나머지는 `false`인지 확인만 한다. 수정하지 않고 `:q`로 나온다.

## [명령 5] [server1] 네임스페이스와 설치

```bash
kubectl create namespace myloki
kubectl get namespace
helm install --namespace myloki --generate-name grafana/loki-stack --version 2.9.11 -f my-values.yaml  # ★ 변경 (책: helm install --namespace myloki --generate-name grafana/loki-stack -f my-values.yaml)
```

**▼ 출력값**
```text
NAME: loki-stack-1700109387
NAMESPACE: myloki
STATUS: deployed
NOTES:
The Loki stack has been deployed to your cluster. Loki can now be added as a datasource in Grafana.
```

## [명령 6] [server1] 설치 확인

```bash
kubectl get all --namespace myloki
```

- `loki-stack-...-0`(로키) 1개와 `promtail` 3개(노드마다)가 `Running`이면 된다(약 2분).

---

## [명령 7] [server1] 로그를 만들 Flask 서비스 띄우기 (12.4.3)

```bash
cd work/ch10/ex02/
ls
kubectl apply -f flask-deploy.yml
kubectl apply -f flask-service.yml
kubectl apply -f flask-ingress.yml
kubectl get all
kubectl get ingress
```

## [단계 1] [윈도우] 접속 확인
- 브라우저 `127.0.0.1:2000/test02` → `hello world!`. 접속할 때마다 Flask 파드에 로그가 남는다.

---

## [단계 2] [윈도우] 로키 데이터 소스 추가 (12.4.4)
- 그라파나(`127.0.0.1:2002`) 메뉴 → **Connections** → **Add new connection**.
- 검색창에 `loki` → **Loki** → **Create a Loki data source**.

## [명령 8] [server1] 로키 서비스 이름 확인

```bash
kubectl get svc --namespace myloki
```

**▼ 출력값**
```text
NAME                             TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)
loki-stack-1700109387            ClusterIP   10.100.223.132   <none>        3100/TCP
loki-stack-1700109387-headless   ClusterIP   None             <none>        3100/TCP
```

## [단계 3] [윈도우] 데이터 소스 정보 입력
| 항목 | 입력 |
|---|---|
| Name | `Loki` |
| HTTP → URL | `http://{로키 서비스 이름}.myloki:3100` |

- URL 형식은 `http://서비스이름.네임스페이스:3100`. 책은 `http://loki-stack-1700109387.myloki:3100`.
- 맨 아래 **Save & test** → `Data source successfully connected.`

## [단계 4] [윈도우] 로그 보기
- 메뉴 → **Explore** → 위쪽 데이터 소스에서 **Loki** 선택.
- 오른쪽 위 **Code** 선택 → 입력창에 `{pod="{Flask 파드 이름}"}` → **Run query**.

## [명령 9] [server1] 파드 이름 확인

```bash
kubectl get pod
```

**▼ 출력값**
```text
NAME                           READY   STATUS    RESTARTS   AGE
deploy-flask-86f477d958-cg8zj  2/2     Running   0          16m
```

- 예: `{pod="deploy-flask-86f477d958-cg8zj"}` → gunicorn 시작 로그 등이 시간 순서로 보인다.

## [명령 10] [server1] 정리

```bash
kubectl delete -f flask-ingress.yml
kubectl delete -f flask-service.yml
kubectl delete -f flask-deploy.yml
kubectl get all
```

---
다음: [../README.md](../README.md)
