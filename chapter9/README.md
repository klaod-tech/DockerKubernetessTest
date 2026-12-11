# 9장: 쿠버네티스 기초

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 9장
> 공식 예제: https://github.com/losskatsu/DockerKubernetes (`work/ch09/ex01~ex15`, `work/app/...`)
> 범위: **기본 명령어 → 디플로이먼트 → 서비스 → 볼륨 → 스테이트풀셋 → 헬름·인그레스·MetalLB → 잡·크론잡**
> 이전: [../chapter8/README.md](../chapter8/README.md) / 다음: [../chapter10/README.md](../chapter10/README.md)

> 특별히 적지 않으면 **myserver01**에서 실행한다. 실습 폴더는 `~/work/ch09/exNN`, 헬름 차트는 `~/work/app/...`이다.

## 진행 순서
| 순서 | 문서 | 내용 | 실습 폴더 | 교재 |
|---|---|---|---|---|
| 1 | [01-basic.md](01-basic.md) | 기본 명령어, 파드를 YAML로 실행 | ex01 | 9.1 |
| 2 | [02-deployment.md](02-deployment.md) | 디플로이먼트, 스케일, 롤아웃 | ex02\~ex04 | 9.2 |
| 3 | [03-service.md](03-service.md) | ClusterIP, NodePort, LoadBalancer, ExternalName | ex05\~ex08 | 9.3 |
| 4 | [04-volume.md](04-volume.md) | emptyDir, hostPath, PV·PVC(NFS) | ex09\~ex11 | 9.4 |
| 5 | [05-statefulset.md](05-statefulset.md) | 스테이트풀셋, 볼륨 클레임 템플릿 | ex12 | 9.5 |
| 6 | [06-helm-ingress-controller.md](06-helm-ingress-controller.md) | 헬름 설치, nginx 인그레스 컨트롤러 | app/helm, app/nginx-ingress-controller | 9.6.1\~9.6.4 |
| 7 | [07-metallb.md](07-metallb.md) | MetalLB로 LoadBalancer IP 받기 | app/metallb | 9.6.5 |
| 8 | [08-ingress.md](08-ingress.md) | 인그레스로 서비스 1개·2개 배포 | ex13, ex14 | 9.6.6\~9.6.7 |
| 9 | [09-job-cronjob.md](09-job-cronjob.md) | 잡, 크론잡 | ex15 | 9.7 |
| - | [troubleshooting.md](troubleshooting.md) | 문서별 오류와 주의사항 | | |
| - | [mock-run.md](mock-run.md) | 모의 실행 기록(예상 화면, 실제로 돌려 본 부분) |  |  |

## 이 장에서 추가하는 VirtualBox 포트 포워딩
| 문서 | 호스트 포트 | 게스트 IP:포트 | 용도 |
|---|---|---|---|
| 03 | 31051 | 10.0.2.5:31001 | NodePort(myserver02) |
| 03 | 31061 | 10.0.2.6:31001 | NodePort(myserver03) |
| 07 | 2000 | 10.0.2.20:80 | 인그레스 컨트롤러(MetalLB가 준 IP) |

## 헬름으로 설치하는 것 (네임스페이스)
| 문서 | 차트 | 책 버전 | 네임스페이스 |
|---|---|---|---|
| 06 | bitnami/nginx-ingress-controller | 9.9.2 | `mynginx` |
| 07 | metallb/metallb | 0.13.12 | `mymetallb` |

## 커밋 지점
| 시점(문서) | 확인할 결과 | 커밋 메시지 예시 |
|---|---|---|
| 03 끝 | 브라우저 `127.0.0.1:31051`에 nginx 화면 | `9장 서비스` |
| 05 끝 | 스테이트풀셋 파드 이름이 `sfs-test01-0, -1, -2` | `9장 볼륨·스테이트풀셋` |
| 08 끝 | 브라우저 `127.0.0.1:2000/test01`, `/test02`에 nginx 화면 | `9장 인그레스` |
| 09 끝 | `kubectl logs`에 `Hello Kubernetes!` | `9장 잡·크론잡` |

## 만들지 않은 절
| 절 | 이유 |
|---|---|
| 9.6.1\~9.6.2 인그레스·헬름 개념, 9.7.1 잡 개념 | 개념 설명만 있다. 각 문서의 "핵심 개념"에 한두 줄로 정리했다. |

---
다음: [../chapter10/README.md](../chapter10/README.md)
