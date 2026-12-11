# 03. 그라파나로 시각화 (교재 12.3)

> 막히면 [troubleshooting.md](troubleshooting.md)

## 핵심 개념
- **그라파나**: 프로메테우스 등에 모인 데이터를 그래프·대시보드로 보여 주는 도구. 02에서 프로메테우스 스택과 함께 이미 설치되었다.
- 그라파나 서비스가 ClusterIP라서 LoadBalancer로 바꿔 MetalLB IP를 받는다.
- 로그인 비밀번호는 쿠버네티스 **시크릿**(민감한 값을 담는 오브젝트)에 base64로 들어 있다.

---

## [명령 1] [server1] 그라파나 서비스 확인

```bash
kubectl get svc --namespace mymonitoring
kubectl get svc {릴리스 이름}-grafana --namespace mymonitoring -o yaml
```

- `-o yaml`: 오브젝트 전체 설정을 YAML로 본다. `spec.type: ClusterIP`를 확인한다.

## [명령 2] [server1] LoadBalancer로 바꾸기

```bash
kubectl patch svc {릴리스 이름}-grafana -n mymonitoring -p '{"spec": {"type": "LoadBalancer"}}'
kubectl get svc --namespace mymonitoring
kubectl get svc {릴리스 이름}-grafana --namespace mymonitoring -o yaml
```

**▼ 출력값**
```text
service/kube-prometheus-stack-1700100539-grafana patched
kube-prometheus-stack-1700100539-grafana   LoadBalancer   10.96.36.25   10.0.2.22   80:32138/TCP   66m
...
  type: LoadBalancer
status:
  loadBalancer:
    ingress:
    - ip: 10.0.2.22
```

- `EXTERNAL-IP`(책은 10.0.2.22)와 `80:32138`의 NodePort 숫자를 메모한다.

## [명령 3] [server1] 로그인 비밀번호 확인

```bash
kubectl get secrets {릴리스 이름}-grafana --namespace mymonitoring -o yaml
kubectl get secrets {릴리스 이름}-grafana --namespace mymonitoring -o jsonpath="{.data.admin-password}" | base64 -d
```

- 첫 줄: 시크릿 안에 `admin-user`, `admin-password`가 인코딩된 상태로 보인다.
- 둘째 줄: 비밀번호만 꺼내 원래 글자로 바꿔 본다. 아이디는 `admin`.

## [단계 1] [윈도우] 포트 포워딩과 로그인
VirtualBox 포트 포워딩에 추가:

| 이름 | 프로토콜 | 호스트 IP | 호스트 포트 | 게스트 IP | 게스트 포트 |
|---|---|---|---|---|---|
| Rule 12 | TCP | | 2002 | 10.0.2.22 | 80 |

- 브라우저 `127.0.0.1:2002` → `Welcome to Grafana` → admin / [명령 3]의 비밀번호.

## [명령 4] [server1] (NOTE) 접속이 안 되면 그라파나 파드 재시작

```bash
kubectl get pods -n mymonitoring
kubectl delete pod {릴리스 이름}-grafana-{나머지} -n mymonitoring
kubectl get pods -n mymonitoring
```

- 지우면 디플로이먼트가 새 그라파나 파드를 띄운다. 새 파드가 `3/3 Running`이 되면 다시 접속한다.
- (NOTE) LoadBalancer로 계속 안 되면 NodePort로 접속할 수 있다: 포트 포워딩 `32138 → 10.0.2.5:32138`(숫자는 [명령 2]의 NodePort) 후 `127.0.0.1:32138`.

---

## [단계 2] [윈도우] 기본 대시보드 보기
- 왼쪽 위 메뉴(≡) → **Dashboards** → **General** 폴더.
- **CoreDNS**, **Kubernetes / API server** 등을 눌러 본다.

## [단계 3] [윈도우] 대시보드 ID 복사
- 브라우저에서 `https://grafana.com/grafana/dashboards/13332-kube-state-metrics-v2/` 접속.
- 오른쪽 아래 **Copy ID to clipboard**(ID: `13332`).

## [단계 4] [윈도우] 대시보드 가져오기
- 그라파나 메뉴 → **Dashboards** → **New** → **Import**.
- `Import via grafana.com` 칸에 `13332` → **Load**.
- 다음 화면 아래쪽 **Prometheus** 칸에서 `Prometheus` 선택 → **Import**.
- Cluster·Node·Deployments 등 패널이 보이면 성공.

---
다음: [04-loki.md](04-loki.md)
