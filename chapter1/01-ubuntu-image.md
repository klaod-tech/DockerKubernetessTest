# 01. 우분투 이미지 다운로드하기 (교재 1.1)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 참고용: 이 PC에는 이미 받아 두었다.

## 핵심 개념
- 가상머신에 설치할 운영체제 설치 파일(`.iso`)을 받는다. 이 책은 **Ubuntu Server 22.04.3 LTS**를 쓴다.
- Server 판은 화면(GUI)이 없고 터미널만 있다. 가볍고, 도커·쿠버네티스 실습에는 터미널이면 충분하다.

---

## [단계 1] 우분투 22.04.3 LTS 이미지 받기
- 우분투 옛 버전 보관소(`https://old-releases.ubuntu.com/releases/22.04.3/`)에서 `ubuntu-22.04.3-live-server-amd64.iso`를 받는다.
- 약 2GB이다. 받은 위치(예: `Downloads`)를 기억해 둔다. 03의 [단계 8]에서 이 파일을 넣는다.
- 공식 사이트 첫 화면에는 최신 22.04.x만 있다. 책과 같은 22.04.3이 필요하면 위 보관소에서 받는다.

---
다음: [02-virtualbox.md](02-virtualbox.md)
