# 02. 버추얼박스 설치하기 (교재 1.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 참고용: 이 PC에는 이미 설치되어 있다.

## 핵심 개념
- **VirtualBox**: 윈도우 위에 가상 컴퓨터(가상머신)를 만들어 다른 운영체제를 돌리는 프로그램이다.
- 실습용 우분투 서버를 이 가상머신 안에 설치한다.

---

## [단계 1] VirtualBox 설치
- VirtualBox 공식 사이트(`https://www.virtualbox.org`) → Downloads → **Windows hosts**를 받는다.
- 설치 파일을 실행하고 기본값으로 **Next**를 눌러 끝까지 진행한다.
- 중간에 "네트워크가 잠깐 끊긴다"는 경고가 나오면 **Yes**. 설치 후 다시 연결된다.
- 설치 중 `Microsoft Visual C++ Redistributable`이 없다는 오류가 나면, Microsoft 사이트에서 **VC_redist.x64.exe**(최신 Visual C++ 재배포 패키지)를 먼저 설치하고 다시 설치한다.
- `Python Core` / `win32api` 관련 경고가 나오면 무시하고 진행해도 된다(이 실습에서 안 씀).

---
다음: [03-create-vm.md](03-create-vm.md)
