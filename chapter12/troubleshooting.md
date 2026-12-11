# 12장 오류와 해결 모음

문서별로 정리했다. 각 문서 맨 위의 "막히면" 링크로 들어온다.

## 01-metrics-server.md

| 상황 | 설명 |
|---|---|
| `kubectl top nodes`가 `Metrics API not available` | 설치 직후면 1분 기다린다. 계속되면 `kubectl logs -n kube-system {metrics-server 파드}`에 `x509: cannot validate certificate`가 있는지 본다 → `--kubelet-insecure-tls` 줄이 빠졌다. |
| 파드가 `0/1 Running`에서 안 바뀜 | 위와 같은 인증서 문제가 대부분이다. my-values를 고친 뒤 `helm upgrade {릴리스 이름} metrics-server/metrics-server -n kube-system -f my-values.yaml`. |
| `helm install`이 YAML 오류 | 추가한 두 줄의 들여쓰기가 위 줄과 다르다. |

## 02-prometheus.md

| 상황 | 설명 |
|---|---|
| `--version 54.0.1`을 빼고 받아서 줄 번호가 다름 | `/Configuration for Prometheus service`, `/serviceMonitorSelectorNilUsesHelmValues`, `/retentionSize`로 검색해서 고친다. 문서는 고친 명령으로 반영해 두었다(★ 변경). |
| 설치 후 프로메테우스 서비스가 ClusterIP | my-values의 `type: NodePort`가 다른 서비스 위치에 들어갔다. 이전 수강생은 `kubectl patch svc {릴리스 이름 앞부분}-prometheus -n mymonitoring -p '{"spec": {"type": "NodePort", "ports": [{"port": 9090, "targetPort": 9090, "nodePort": 30090}]}}'`로 바꿨다. |
| `helm install`이 시간 초과 | 이미지가 많아서 오래 걸린다. `kubectl get pods -n mymonitoring`으로 진행 상황을 본다. 메모리가 부족하면 다른 실습 오브젝트를 지운다. |
| `127.0.0.1:8080`이 안 열림 | `kubectl port-forward`를 `Ctrl + C`로 이미 끝냈거나 `--address 0.0.0.0`이 빠졌다. |
| `127.0.0.1:30090`이 안 열림 | 포트 포워딩 게스트 IP·포트(10.0.2.5:30090) 확인. |

## 03-grafana.md

| 상황 | 설명 |
|---|---|
| `kubectl patch`가 `NotFound` | 서비스 이름이 다르다. `kubectl get svc -n mymonitoring`에서 `...-grafana`를 복사한다. |
| 로그인 페이지가 안 열림 | 책 NOTE대로 그라파나 파드를 지워 재시작하거나 NodePort로 접속한다. |
| `Invalid username or password` | `base64 -d` 결과 끝에 프롬프트가 붙어 나와서 잘못 복사하기 쉽다. 프롬프트 앞까지만 복사한다. |
| 대시보드 Import에서 `Prometheus` 선택 칸이 비어 있음 | 데이터 소스 목록에 Prometheus가 없다. **Connections → Data sources**에 Prometheus(default)가 있는지 확인한다. |

## 04-loki.md

| 상황 | 설명 |
|---|---|
| `Save & test`가 `Unable to connect with Loki` | URL의 서비스 이름·네임스페이스 오타 또는 로키 파드가 아직 준비 전(`0/1`). `-headless`가 아닌 이름을 쓴다. |
| Explore에 로그가 안 나옴 | 오른쪽 위 시간 범위를 `Last 1 hour` 이상으로 늘리고, 파드 이름 오타를 확인한다. |
| 로그 위쪽 볼륨 그래프(Logs volume)에 오류 표시 | loki-stack 2.9.11의 로키(2.6.x)가 최신 그라파나의 볼륨 기능을 지원하지 않아서 나는 경고이다. 아래 로그 목록은 정상으로 보인다. (이전 수강생 기록) |
| promtail 파드가 `CrashLoopBackOff`, 로그에 `too many open files` | 노드의 inotify 한도 문제. 각 노드에서 `sudo sysctl -w fs.inotify.max_user_instances=512`. |
