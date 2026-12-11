# 01. 메트릭 서버 (교재 12.1)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/app/metric-server/metrics-server-3.11.0/my-values.yaml`

## 핵심 개념
- **메트릭 서버**: 각 노드의 kubelet에서 CPU·메모리 사용량을 모아 오는 프로그램. 파드 자동 확장(HPA)과 `kubectl top`이 이 값을 쓴다.
- 실습 클러스터의 kubelet 인증서는 정식 인증서가 아니라서 `--kubelet-insecure-tls` 옵션을 넣어야 수집이 된다.

---

## [명령 1] [server1] 폴더 만들기

```bash
cd work/app/
ls
mkdir metric-server
ls
cd metric-server/
```

## [명령 2] [server1] 저장소 추가와 검색

```bash
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm repo update
helm search repo metric
```

**▼ 출력값**
```text
NAME                            CHART VERSION   APP VERSION   DESCRIPTION
bitnami/metrics-server          6.6.2           0.6.4         Metrics Server aggregates resource usage data, ...
metrics-server/metrics-server   3.11.0          0.6.4         Metrics Server is a scalable, efficient source ...
```

- `metrics-server/metrics-server`를 쓴다.

## [명령 3] [server1] 차트 내려받기

```bash
helm pull metrics-server/metrics-server --version 3.11.0  # ★ 변경 (책: helm pull metrics-server/metrics-server)
ls
tar xvfz metrics-server-3.11.0.tgz
ls
mv metrics-server metrics-server-3.11.0
cd metrics-server-3.11.0/
ls
cp values.yaml my-values.yaml
ls
```

- `--version 3.11.0`: 책과 같은 차트 버전을 받는다. 빼면 최신 차트가 받아져 파일·폴더 이름과 설정 줄 번호가 책과 달라진다.

## [명령 4] [server1] 설정 수정

```bash
vim my-values.yaml
```

## [파일] [server1] \~/work/app/metric-server/metrics-server-3.11.0/my-values.yaml (defaultArgs 부분)

```yaml
defaultArgs:
  - --cert-dir=/tmp
  - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
  - --kubelet-use-node-status-port
  - --metric-resolution=15s
  - --kubelet-insecure-tls
  - --kubelet-preferred-address-types=InternalIP
```

- 아래 두 줄을 추가한다(책 기준 96번째 줄 근처, `/defaultArgs`로 찾는다).
- `--kubelet-insecure-tls`: kubelet 인증서 검사를 건너뛴다.
- `--kubelet-preferred-address-types=InternalIP`: 노드에 접속할 때 내부 IP(10.0.2.x)를 쓴다.
- 들여쓰기는 위 네 줄과 **똑같이** 스페이스 2칸 + `- `로 맞춘다.

## [명령 5] [server1] 설치 전 kube-system 확인

```bash
kubectl get all --namespace kube-system
```

- 아직 `metrics-server` 관련 오브젝트가 없다.

## [명령 6] [server1] 설치

```bash
helm install --namespace kube-system --generate-name metrics-server/metrics-server --version 3.11.0 -f my-values.yaml  # ★ 변경 (책: helm install --namespace kube-system --generate-name metrics-server/metrics-server -f my-values.yaml)
kubectl get all --namespace kube-system
```

**▼ 출력값**
```text
NAME: metrics-server-1700056961
NAMESPACE: kube-system
STATUS: deployed
...
pod/metrics-server-1700056961-688cf564cd-bsjw9   1/1   Running   0   51s
```

## [명령 7] [server1] 사용량 확인 (12.1.2)

```bash
kubectl top nodes
kubectl top pod --namespace kube-system
```

- 설치 직후 1분쯤은 `metrics not available yet`이 나올 수 있다.

**▼ 출력값**
```text
NAME         CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
myserver01   281m         7%     2763Mi          35%
myserver02   65m          1%     1678Mi          21%
myserver03   95m          2%     2307Mi          29%
```

---
다음: [02-prometheus.md](02-prometheus.md)
