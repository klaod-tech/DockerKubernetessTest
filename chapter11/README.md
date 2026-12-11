# 11장: 깃허브 액션과 ArgoCD를 활용한 CI/CD

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 11장
> 공식 예제: https://github.com/losskatsu/DockerKubernetes (`work/ch11/ex01~ex02`, `work/app/argocd`)
> 범위: **깃 설치 → 깃허브 액션으로 Hello World·도커 빌드 테스트(CI) → ArgoCD 설치 → 깃허브 저장소를 ArgoCD로 배포(CD)**
> 이전: [../chapter10/README.md](../chapter10/README.md) / 다음: [../chapter12/README.md](../chapter12/README.md)

> 깃허브 계정이 필요하다. 책 화면의 깃허브 ID는 `losskatsu`이다. 이 문서에서는 `{깃허브 ID}`로 적었다.
> 9장 07(MetalLB)이 되어 있어야 ArgoCD 서버가 외부 IP를 받는다.

## 진행 순서
| 순서 | 문서 | 내용 | 실습 폴더 | 교재 |
|---|---|---|---|---|
| 1 | [01-prepare.md](01-prepare.md) | MetalLB 확인, 깃허브 가입, 깃 설치 | - | 11.1\~11.2 |
| 2 | [02-github-actions.md](02-github-actions.md) | Hello World 워크플로, Flask 도커 빌드 테스트 | ex01 | 11.3(깃허브 액션) |
| 3 | [03-argocd-install.md](03-argocd-install.md) | 헬름으로 ArgoCD 설치, 로그인 | app/argocd | 11.3.1(ArgoCD) |
| 4 | [04-argocd-deploy.md](04-argocd-deploy.md) | 깃허브 저장소 연결, 앱 생성·동기화·수정·삭제 | ex02 | 11.3.2(ArgoCD) |
| - | [troubleshooting.md](troubleshooting.md) | 문서별 오류와 주의사항 | | |
| - | [mock-run.md](mock-run.md) | 모의 실행 기록(예상 화면, 실제로 돌려 본 부분) |  |  |

- 책에서 "11.3"이 깃허브 액션 절과 ArgoCD 절에 두 번 쓰였다. 위 표는 책 제목 그대로 적었다.

## 이 장에서 추가하는 VirtualBox 포트 포워딩
| 문서 | 호스트 포트 | 게스트 IP:포트 | 용도 |
|---|---|---|---|
| 03 | 2001 | 10.0.2.21:80 | ArgoCD 웹 화면(MetalLB가 준 IP) |

## 깃허브 저장소
| 저장소 이름 | 만드는 곳 | 내용 |
|---|---|---|
| `github-actions-practice` | 02 | 워크플로 2개 + Flask 앱 |
| `argocd-practice` | 04 | `deployment.yml`, `service.yml` |

## 커밋 지점
| 시점(문서) | 확인할 결과 | 커밋 메시지 예시 |
|---|---|---|
| 02 끝 | 깃허브 Actions 탭에 `flask docker test` 초록 체크 | `11장 깃허브 액션` |
| 04 끝 | ArgoCD 앱이 `Healthy`, `Synced` | `11장 ArgoCD 배포` |

## 만들지 않은 절
| 절 | 이유 |
|---|---|
| 11.1 CI/CD의 이해 | 개념 설명만 있다. CI = 코드를 합칠 때마다 자동으로 빌드·테스트, CD = 테스트를 통과한 결과를 자동으로 배포(할 준비)하는 것. |

---
다음: [../chapter12/README.md](../chapter12/README.md)
