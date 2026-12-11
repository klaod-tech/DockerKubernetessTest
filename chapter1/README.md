# 1장: 실습 환경 구축하기

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 1장
> 범위: **우분투 이미지 → 버추얼박스 → 가상머신 생성·우분투 설치 → 네트워크(NAT 네트워크·포트 포워딩) → PuTTY 접속 → vim·리눅스 기초 명령어**
> 이전: [../README.md](../README.md) / 다음: [../chapter2/README.md](../chapter2/README.md)

> **이 PC에는 우분투 이미지·VirtualBox·PuTTY가 이미 설치되어 있다.** 01\~08은 처음부터 다시 만들 때 보는 **참고용**이고, 실제로 할 일은 [00-check.md](00-check.md)의 확인뿐이다.

## 문서 읽는 법 (1장)
- 1장은 대부분 화면 작업이라 `[단계 N]`(클릭·선택·입력)이 많다. 터미널 입력은 `[명령 N]`으로 적었다.
- 메뉴 이름은 VirtualBox 7.x 영어/한국어 화면 기준이다. 버전에 따라 위치가 조금 다를 수 있다.

## 진행 순서
| 순서 | 문서 | 내용 | 교재 |
|---|---|---|---|
| 0 | [00-check.md](00-check.md) | **이미 설치된 환경 확인 (실제로 할 것)** | - |
| 1 | [01-ubuntu-image.md](01-ubuntu-image.md) | 우분투 22.04.3 LTS 이미지 다운로드 | 1.1 |
| 2 | [02-virtualbox.md](02-virtualbox.md) | 버추얼박스 설치 | 1.2 |
| 3 | [03-create-vm.md](03-create-vm.md) | 가상머신 생성·설정 (메모리·CPU·디스크·이미지 삽입) | 1.3 |
| 4 | [04-install-ubuntu.md](04-install-ubuntu.md) | 우분투 서버 설치, net-tools·SSH 확인 | 1.4 |
| 5 | [05-network.md](05-network.md) | NAT 네트워크 만들기, 포트 포워딩 | 1.5 |
| 6 | [06-putty.md](06-putty.md) | PuTTY 설치·접속·세션 저장 | 1.6 |
| 7 | [07-initial-setting.md](07-initial-setting.md) | 초기 설정 (작업 폴더 `work`) | 1.7 |
| 8 | [08-vim-linux.md](08-vim-linux.md) | vim과 리눅스 기초 명령어 | 1.8 |
| - | [troubleshooting.md](troubleshooting.md) | 문서별 오류와 주의사항 | |

## 실습 정보 한눈에
| 항목 | 값 |
|---|---|
| 우분투 이미지 | Ubuntu Server 22.04.3 LTS |
| 가상머신 이름 | `ubuntu-server01` |
| 종류 / 버전 | Linux / Ubuntu (64-bit) |
| 메모리 / CPU | 8192MB / 4개 |
| 하드 디스크 | 100GB |
| 비디오 메모리 | 128MB |
| Your name / 서버 이름 | `pikachu` / `myserver01` |
| 사용자 이름 / 비밀번호 | `eevee` / `1234` (실습용) |
| 네트워크 | NAT 네트워크 (DHCP 사용) |
| 포트 포워딩 | 호스트 22 → 게스트(가상머신 IP) 22 |
| PuTTY 접속 | `127.0.0.1` 포트 22, 저장 세션 `ubuntu-server01` |

## 커밋 지점
1장은 가상머신 안에서 하는 작업이라 **레포에 올릴 코드 파일이 없다.** 이 문서들만 커밋한다.

| 시점 | 확인할 결과 | 커밋 메시지 예시 |
|---|---|---|
| 00 확인 끝 | PuTTY로 `eevee@myserver01` 접속, `~/work` 폴더 있음 | `1장 실습 환경 확인` |

## 만들지 않은 절
없음 (1.1\~1.8 모두 문서로 만들었다).
