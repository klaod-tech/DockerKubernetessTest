# 12장 모의 실행 기록

> **실제 VM에서 돌린 결과가 아니다.** 앞 장까지 끝낸 학생이 이 장 문서를 그대로 따라 했다고 가정한 예상 화면과 막힐 만한 곳이다. IP·ID·시간·파드 이름 뒤 글자는 사람마다 다르다.

## 실제로 검사한 것
- metrics-server 3.11.0, kube-prometheus-stack 54.0.1, loki-stack 2.9.11 차트가 저장소에 있음(최신은 각각 3.14.0, 94.7.1, 2.10.3이라 `--version` 고정이 필요).
- 문서의 my-values 수정 내용은 저자 깃허브의 my-values.yaml과 원본 values.yaml을 비교해 뽑은 것이다(metrics-server 2줄, prometheus 3곳).

## 판정 요약
| 문서 | 판정 | 주의 |
|---|---|---|
| 01-metrics-server | 통과 | 추가하는 두 줄 들여쓰기. 설치 직후 1분은 `metrics not available yet` |
| 02-prometheus | 통과 | 설치가 오래 걸림(2\~5분). 메모리가 빠듯하면 앞 장 오브젝트를 지움 |
| 03-grafana | 통과 | `base64 -d` 결과 끝에 프롬프트가 붙어 나옴 → 프롬프트 앞까지만 복사 |
| 04-loki | 통과 | URL은 `-headless`가 아닌 서비스 이름. Logs volume 그래프 경고는 무시 |

## 주요 화면
```text
eevee@myserver01:~$ kubectl top nodes
NAME         CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
myserver01   281m         7%     2763Mi          35%
myserver02   65m          1%     1678Mi          21%
myserver03   95m          2%     2307Mi          29%
eevee@myserver01:~$ kubectl get svc -n mymonitoring | grep -E "prometheus |grafana"
kube-prometheus-stack-1700-prometheus      NodePort    10.107.201.98   <none>   9090:30090/TCP,8080:32501/TCP
kube-prometheus-stack-1700100539-grafana   ClusterIP   10.96.36.25     <none>   80/TCP
eevee@myserver01:~$ kubectl patch svc kube-prometheus-stack-1700100539-grafana -n mymonitoring -p '{"spec": {"type": "LoadBalancer"}}'
service/kube-prometheus-stack-1700100539-grafana patched
(그라파나) Connections → Loki → URL http://loki-stack-1700109387.myloki:3100 → Save & test
Data source successfully connected.
(그라파나 Explore) {pod="deploy-flask-86f477d958-cg8zj"} → gunicorn 시작 로그
```

## 주의할 곳
- 메모리: 이 장까지 오면 프로메테우스·그라파나·로키가 함께 떠서 노드 메모리를 많이 쓴다. 02·03 VM을 4096MB로 낮췄다면 파드가 `Pending`(Insufficient memory)될 수 있다 → 앞 장의 인그레스·ArgoCD 실습 오브젝트를 지우거나 메모리를 올린다.
