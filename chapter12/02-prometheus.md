# 02. 프로메테우스 설치와 데이터 확인 (교재 12.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/app/prometheus/kube-prometheus-stack-54.0.1/my-values.yaml`

## 핵심 개념
- **프로메테우스**: 노드·파드의 성능 수치(메트릭)를 일정 간격으로 모아 저장하는 모니터링 도구.
- **kube-prometheus-stack**: 프로메테우스 + 그라파나 + node-exporter(노드 수치 수집기) + alertmanager(경고 전송) 등을 한 번에 설치하는 차트. 그래서 그라파나도 이 문서에서 함께 설치된다.
- 수집 경로: 각 노드의 **node-exporter(9100번)** → 프로메테우스(9090번) → 그라파나 화면.

---

## [명령 1] [server1] 폴더 만들기 (12.2.2)

```bash
cd work/app/
ls
mkdir prometheus
cd prometheus/
```

## [명령 2] [server1] 저장소 추가와 검색

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus
```

**▼ 출력값**
```text
NAME                                         CHART VERSION   APP VERSION
prometheus-community/kube-prometheus-stack   54.0.1          v0.69.1
prometheus-community/prometheus              25.6.0          v2.47.2
```

- `prometheus-community/kube-prometheus-stack`을 쓴다.

## [명령 3] [server1] 차트 내려받기

```bash
helm pull prometheus-community/kube-prometheus-stack --version 54.0.1  # ★ 변경 (책: helm pull prometheus-community/kube-prometheus-stack)
ls
tar xvfz kube-prometheus-stack-54.0.1.tgz
ls
mv kube-prometheus-stack kube-prometheus-stack-54.0.1
ls
cd kube-prometheus-stack-54.0.1/
ls
cp values.yaml my-values.yaml
ls
```

- `--version 54.0.1`: 책과 같은 차트 버전을 받는다. 빼면 최신 차트가 받아져 파일·폴더 이름과 설정 줄 번호가 책과 달라진다.

## [명령 4] [server1] 설정 수정

```bash
vim my-values.yaml
```

## [파일] [server1] \~/work/app/prometheus/kube-prometheus-stack-54.0.1/my-values.yaml (바꿀 4곳)

```yaml
## Configuration for Prometheus service
##
  service:
    ...
    nodePort: 30090
    ...
    type: NodePort                                   # 2643번째 줄: ClusterIP → NodePort

    serviceMonitorSelectorNilUsesHelmValues: false   # 3093번째 줄: true → false

    retention: 10d                                   # 3180번째 줄: 그대로 둔다

    retentionSize: "1GiB"                            # 3184번째 줄: "" → "1GiB"
```

- 줄 번호는 54.0.1 기준이다. vim 명령 모드에서 `:2643`처럼 입력하면 그 줄로 간다. 오른쪽 `#` 설명은 입력하지 않는다.
- `type: NodePort`: **프로메테우스** 서비스(`prometheus.service`)를 30090번 NodePort로 연다. 같은 이름의 `type:`이 파일에 여러 개 있으니 위쪽 주석이 `Configuration for Prometheus service`인 곳을 고친다.
- `serviceMonitorSelectorNilUsesHelmValues: false`: 이 헬름 릴리스가 만든 것 말고 다른 ServiceMonitor도 수집 대상으로 삼는다.
- `retention`: 데이터 보관 기간, `retentionSize`: 보관 최대 용량.
- `storageSpec: {}`(PVC 설정)는 이 실습에서 쓰지 않으므로 그대로 둔다.

## [명령 5] [server1] 그라파나 설정 보기

```bash
cd charts/
ls
cd grafana/
ls
vim values.yaml
```

## [파일] [server1] \~/work/app/prometheus/kube-prometheus-stack-54.0.1/charts/grafana/values.yaml (책이 보여 주는 부분)

```yaml
service:
  enabled: true
  type: NodePort        # 199번째 줄: ClusterIP → NodePort 또는 LoadBalancer
  port: 80
  targetPort: 3000
...
persistence:            # 337번째 줄: PVC를 쓸 때만 enabled: true
  type: pvc
  enabled: false
  # storageClassName: default
  accessModes:
    - ReadWriteOnce
  size: 10Gi
```

- 책은 그라파나 서비스 타입을 여기서 바꾸지만, [명령 7]이 **저장소의 차트**(`prometheus-community/...`)로 설치하기 때문에 이 파일 수정은 실제로 반영되지 않는다. 03 문서에서 `kubectl patch`로 다시 바꾸므로 결과에는 문제가 없다.

## [명령 6] [server1] 네임스페이스

```bash
cd ../../
kubectl create namespace mymonitoring
kubectl get namespace
```

## [명령 7] [server1] 설치

```bash
helm install --namespace mymonitoring --generate-name prometheus-community/kube-prometheus-stack --version 54.0.1 -f my-values.yaml  # ★ 변경 (책: helm install --namespace mymonitoring --generate-name prometheus-community/kube-prometheus-stack -f my-values.yaml)
```

- 다른 차트보다 오래 걸린다(2\~5분).
- 책 화면의 프롬프트에 `kube-prometheus-stack-48.2.2`가 보이지만 54.0.1 폴더에서 실행한다.

**▼ 출력값**
```text
NAME: kube-prometheus-stack-1700100539
NAMESPACE: mymonitoring
STATUS: deployed
NOTES:
kube-prometheus-stack has been installed. Check its status by running:
  kubectl --namespace mymonitoring get pods -l "release=kube-prometheus-stack-1700100539"
```

## [명령 8] [server1] 설치 확인

```bash
kubectl get all --namespace mymonitoring
```

- alertmanager, operator, grafana(3/3), kube-state-metrics, node-exporter(노드마다 1개), prometheus(2/2)가 모두 `Running`이면 된다.

---

## [명령 9] [server1] 서비스 확인 (12.2.3)

```bash
kubectl get svc --namespace mymonitoring
```

**▼ 출력값**
```text
kube-prometheus-stack-1700-prometheus                   NodePort    10.107.201.98   <none>   9090:30090/TCP,8080:32501/TCP
kube-prometheus-stack-1700100539-grafana                ClusterIP   10.96.36.25     <none>   80/TCP
kube-prometheus-stack-1700100539-prometheus-node-exporter   ClusterIP   10.104.231.247  <none>   9100/TCP
```

- node-exporter는 **9100**번, 프로메테우스는 NodePort **30090**번이다.

## [명령 10] [server1] node-exporter를 밖에서 보기 (포트 포워드)

```bash
kubectl port-forward --address 0.0.0.0 svc/{릴리스 이름}-prometheus-node-exporter 8080:9100 --namespace mymonitoring
```

- `{릴리스 이름}`: [명령 7]의 `NAME`(책은 `kube-prometheus-stack-1700100539`).
- `kubectl port-forward`: myserver01의 8080번으로 들어온 요청을 서비스의 9100번으로 넘긴다. **켜져 있는 동안만** 동작한다.
- `--address 0.0.0.0`: myserver01 밖(PC)에서 들어오는 요청도 받는다.

**▼ 출력값**
```text
Forwarding from 0.0.0.0:8080 -> 9100
Handling connection for 8080
```

## [단계 1] [윈도우] 포트 포워딩 추가와 확인
VirtualBox NAT Networks 포트 포워딩에 추가:

| 이름 | 프로토콜 | 호스트 IP | 호스트 포트 | 게스트 IP | 게스트 포트 |
|---|---|---|---|---|---|
| Rule 10 | TCP | | 8080 | 10.0.2.4 | 8080 |

- 브라우저 `127.0.0.1:8080` → `Node Exporter` 화면 → **Metrics** 클릭 시 수치 목록.
- 확인 후 터미널에서 `Ctrl + C`로 포트 포워드를 끝낸다.

## [단계 2] [윈도우] 프로메테우스 화면 접속
VirtualBox 포트 포워딩에 추가:

| 이름 | 프로토콜 | 호스트 IP | 호스트 포트 | 게스트 IP | 게스트 포트 |
|---|---|---|---|---|---|
| Rule 11 | TCP | | 30090 | 10.0.2.5 | 30090 |

- 브라우저 `127.0.0.1:30090` → 프로메테우스 화면.
- 검색창에 `machine_cpu_cores`, `kube_node_info` 등을 넣고 **Execute**.
- 메뉴 **Status → Targets**: 수집 대상 목록, **Status → Configuration**: 설정 내용.

---
다음: [03-grafana.md](03-grafana.md)
