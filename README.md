# 한 권으로 배우는 도커 & 쿠버네티스 (1\~12장)

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 1\~12장
> 공식 예제: https://github.com/losskatsu/DockerKubernetes (`work/chNN/exNN`, 헬름 차트는 `work/app/...`)
> 범위: **1부(1\~6장) 도커** — 실습 환경, 도커 기초, django·Flask 컨테이너 / **2부(7\~12장) 쿠버네티스** — 클러스터 구축, 기초 오브젝트, 웹 서비스 배포, CI/CD, 모니터링

> 실습 환경: **Windows + VirtualBox 7.x + Ubuntu Server 22.04.3 LTS 가상머신 + PuTTY 0.78**. 2장부터 명령은 모두 PuTTY 창(우분투 터미널)에서 실행한다. 8장부터는 VM 3대(myserver01\~03)를 쓴다.

## 실행 위치 표시 (이 PC 기준)
| 표시 | 어디서 | PuTTY 접속 |
|---|---|---|
| `[server1]` | myserver01 PuTTY 창 | `127.0.0.1` : `22` |
| `[server2]` | myserver02 PuTTY 창 | `127.0.0.1` : `2202` |
| `[server3]` | myserver03 PuTTY 창 | `127.0.0.1` : `2203` |
| `[server1·server2·server3]` | 세 창 모두 | |
| `[윈도우]` | VirtualBox 설정, 브라우저, GitHub·도커 허브 웹 | |

- 실습 환경(도커, 쿠버네티스 3노드, 헬름·인그레스 컨트롤러·MetalLB)은 `setting/`으로 **이미 구축되어 있다.** 그래서 1·8장과 9장 06·07의 설치 명령은 지우고 **확인 명령만** 남겼다. 3장(도커 설치)은 명령을 남겨 두되, 버전이 바뀌지 않게 `--no-upgrade`와 ⚠️ 주의점을 넣었다. `sudo apt upgrade` 같은 전체 업데이트도 하지 않는다.

## 문서 읽는 법
- `[단계 N]` 하나 = 화면에서 할 일(클릭·선택·입력) 하나.
- `[명령 N]` 하나 = 터미널에 붙여 넣고 Enter로 실행하는 묶음 하나.
- `[파일] 경로` 블록 = vim으로 그 경로에 만들(또는 고칠) 파일 내용.
- 코드 아래 글머리(`- 코드: 설명`)는 그 줄이 하는 일이다. 입력하지 않는다.
- **▼ 출력값** 블록은 실행 결과이다(IP·ID·시간·버전은 내 결과와 달라도 괜찮다).
- 책과 다르게 고친 줄은 `# ★ 변경 (책: ...)` 으로 표시한다.

## 미리 해 두는 기본 세팅
- [setting/README.md](setting/README.md): 도커 설치(3장) + 쿠버네티스 클러스터 구성(8장) + (선택) 헬름·인그레스 컨트롤러·MetalLB(9.6)를 명령만 모아 둔 문서.

## 진행 순서
| 순서 | 문서 | 내용 | 교재 |
|---|---|---|---|
| 1 | [chapter1/README.md](chapter1/README.md) | 우분투·버추얼박스·PuTTY 실습 환경, vim·리눅스 기초 명령어 | 1장 |
| 2 | [chapter2/README.md](chapter2/README.md) | 사전 기초 지식, 도커 기초 지식 | 2장 |
| 3 | [chapter3/README.md](chapter3/README.md) | 도커 설치, hello world | 3장 |
| 4 | [chapter4/README.md](chapter4/README.md) | 도커 기초 개념·명령어, 컨테이너 네트워크, 스토리지 | 4장 |
| 5 | [chapter5/README.md](chapter5/README.md) | YAML 기초, django·Nginx·PostgreSQL 연동, 도커 컴포즈 | 5장 |
| 6 | [chapter6/README.md](chapter6/README.md) | Nginx·Flask 연동, 도커 컴포즈 | 6장 |
| 7 | [chapter7/README.md](chapter7/README.md) | 쿠버네티스 기본 구조(개념) | 7장 |
| 8 | [chapter8/README.md](chapter8/README.md) | VM 3대 구성, kubeadm으로 클러스터 구축 | 8장 |
| 9 | [chapter9/README.md](chapter9/README.md) | 파드·디플로이먼트·서비스·볼륨·스테이트풀셋, 헬름·인그레스·MetalLB, 잡·크론잡 | 9장 |
| 10 | [chapter10/README.md](chapter10/README.md) | 도커 허브, django·Flask를 인그레스로 배포 | 10장 |
| 11 | [chapter11/README.md](chapter11/README.md) | 깃허브 액션(CI), ArgoCD(CD) | 11장 |
| 12 | [chapter12/README.md](chapter12/README.md) | 메트릭 서버, 프로메테우스, 그라파나, 로키 | 12장 |

## 7장 이후 VirtualBox 포트 포워딩 전체 (NatNetwork)
| 호스트 포트 | 게스트 IP:포트 | 용도 | 장 |
|---|---|---|---|
| 31051 / 31061 | 10.0.2.5:31001 / 10.0.2.6:31001 | NodePort 실습 | 9 |
| 2000 | 10.0.2.20:80 | 인그레스 컨트롤러 | 9\~12 |
| 2001 | 10.0.2.21:80 | ArgoCD | 11 |
| 8080 | 10.0.2.4:8080 | node-exporter(포트 포워드) | 12 |
| 30090 | 10.0.2.5:30090 | 프로메테우스 | 12 |
| 2002 | 10.0.2.22:80 | 그라파나 | 12 |
- 10.0.2.20\~22는 MetalLB가 설치 순서대로 나눠 준 IP이다. 실제로 받은 `EXTERNAL-IP`에 맞춘다.
