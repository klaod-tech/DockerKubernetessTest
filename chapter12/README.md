# 12장: 쿠버네티스 모니터링

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 12장
> 공식 예제: https://github.com/losskatsu/DockerKubernetes (`work/app/metric-server`, `work/app/prometheus`, `work/app/loki`)
> 범위: **메트릭 서버(kubectl top) → 프로메테우스 스택 설치 → 그라파나 대시보드 → 로키로 파드 로그 보기**
> 이전: [../chapter11/README.md](../chapter11/README.md) / 다음: [../README.md](../README.md)

> 9장 07(MetalLB), 10장 03(Flask 이미지·yml)이 있어야 끝까지 진행된다.

## 진행 순서
| 순서 | 문서 | 내용 | 설치 폴더 | 교재 |
|---|---|---|---|---|
| 1 | [01-metrics-server.md](01-metrics-server.md) | 메트릭 서버 설치, `kubectl top` | app/metric-server | 12.1 |
| 2 | [02-prometheus.md](02-prometheus.md) | kube-prometheus-stack 설치, node-exporter·프로메테우스 화면 | app/prometheus | 12.2 |
| 3 | [03-grafana.md](03-grafana.md) | 그라파나 접속, 기본 대시보드, 대시보드 가져오기 | (02에 포함) | 12.3 |
| 4 | [04-loki.md](04-loki.md) | 로키 설치, 그라파나에서 파드 로그 조회 | app/loki | 12.4 |
| - | [troubleshooting.md](troubleshooting.md) | 문서별 오류와 주의사항 | | |
| - | [mock-run.md](mock-run.md) | 모의 실행 기록(예상 화면, 실제로 돌려 본 부분) |  |  |

## 헬름으로 설치하는 것
| 문서 | 차트 | 책 버전 | 네임스페이스 |
|---|---|---|---|
| 01 | metrics-server/metrics-server | 3.11.0 | `kube-system` |
| 02 | prometheus-community/kube-prometheus-stack | 54.0.1 | `mymonitoring` |
| 04 | grafana/loki-stack | 2.9.11 | `myloki` |

## 이 장에서 추가하는 VirtualBox 포트 포워딩
| 문서 | 호스트 포트 | 게스트 IP:포트 | 용도 |
|---|---|---|---|
| 02 | 8080 | 10.0.2.4:8080 | node-exporter(포트 포워드 중일 때만) |
| 02 | 30090 | 10.0.2.5:30090 | 프로메테우스(NodePort) |
| 03 | 2002 | 10.0.2.22:80 | 그라파나(MetalLB가 준 IP) |

## 커밋 지점
| 시점(문서) | 확인할 결과 | 커밋 메시지 예시 |
|---|---|---|
| 01 끝 | `kubectl top nodes`에 3대 CPU·메모리 | `12장 메트릭 서버` |
| 03 끝 | 그라파나 kube-state-metrics-v2 대시보드 | `12장 프로메테우스·그라파나` |
| 04 끝 | 그라파나 Explore에서 Flask 파드 로그 | `12장 로키` |

## 만들지 않은 절
| 절 | 이유 |
|---|---|
| 12.2.1 프로메테우스의 개념, 12.4.1 로키의 개념 | 개념 설명만 있다. 각 문서 "핵심 개념"에 짧게 정리했다. |

---
다음: [../README.md](../README.md)
