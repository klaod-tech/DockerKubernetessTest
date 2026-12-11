# 3장: 도커 설치

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 3장
> 범위: **3.1 사전 준비 사항 → 3.2 도커 설치 → 3.3 hello world**
> 이전: [../chapter2/README.md](../chapter2/README.md) / 다음: [../chapter4/README.md](../chapter4/README.md)

> 실습 환경: 1장에서 만든 `ubuntu-server01`(Ubuntu Server 22.04.3 LTS)에 **PuTTY로 접속한 상태**(`eevee@myserver01:~$`)에서 진행한다.

## 문서 읽는 법
- `[명령 N]` 하나 = PuTTY에 붙여 넣고(마우스 오른쪽 클릭) Enter로 실행하는 묶음 하나.
- `sudo`가 비밀번호를 물으면 `1234`. 입력해도 화면에 안 보이는 것이 정상이다.
- `Do you want to continue? [Y/n]`이 나오면 `y` → Enter.

## 진행 순서
| 순서 | 문서 | 내용 | 교재 |
|---|---|---|---|
| 1 | [01-prepare.md](01-prepare.md) | 패키지 목록 갱신, 필요한 도구 설치, 도커 저장소 키·주소 등록 | 3.1 |
| 2 | [02-install-docker.md](02-install-docker.md) | 도커 엔진 설치, 서비스 확인, 사용자 권한 | 3.2 |
| 3 | [03-hello-world.md](03-hello-world.md) | 버전 확인, hello-world 컨테이너 실행 | 3.3 |
| - | [troubleshooting.md](troubleshooting.md) | 문서별 오류와 주의사항 | |

## 커밋 지점
3장은 가상머신에 프로그램을 설치하는 장이라 **레포에 올릴 코드 파일이 없다.** 이 문서들만 커밋한다.

| 시점(문서·명령) | 확인할 결과 | 커밋 메시지 예시 |
|---|---|---|
| 03 [명령 2] | `Hello from Docker!` | `3장 도커 설치, hello world` |

## 만들지 않은 절
없음 (3.1\~3.3 모두 문서로 만들었다).
