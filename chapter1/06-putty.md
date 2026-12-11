# 06. PuTTY를 설치하고 가상 서버에 접속하기 (교재 1.6)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 참고용: 이 PC에는 이미 설치되어 있다.

## 핵심 개념
- **PuTTY**: 윈도우에서 SSH로 리눅스 서버에 접속하는 프로그램이다. VirtualBox 창보다 복사·붙여넣기가 편하다.
- 05의 포트 포워딩 덕분에 `127.0.0.1:22`(내 PC)로 접속하면 가상머신으로 연결된다.
- PuTTY에서 **붙여넣기는 마우스 오른쪽 클릭**, **복사는 드래그**만 하면 된다.

---

## [단계 1] [윈도우] PuTTY 설치
- PuTTY 공식 사이트에서 `putty-64bit-0.78-installer.msi`를 받아 실행 → 기본값으로 설치.

## [단계 2] [윈도우] 접속
- 가상머신(`ubuntu-server01`)이 켜져 있는지 확인한다.
- PuTTY 실행 → Host Name (or IP address): `127.0.0.1`, Port: `22`, Connection type: SSH → **Open**.
- 처음 접속하면 보안 경고(Security Alert)가 나온다 → **Accept**.

## [단계 3] [윈도우] 로그인
- `login as:` → `eevee`, `password:` → `1234`.

**▼ 출력값 (일부)**
```
eevee@myserver01:~$
```

## [단계 4] [윈도우] 글꼴 바꾸고 세션 저장 (선택)
- PuTTY를 닫았다가 다시 실행 → Host Name에 `127.0.0.1` 입력.
- 왼쪽 **Window → Appearance** → Font settings의 **Change...** 에서 글꼴·크기 변경 → 확인.
- 왼쪽 맨 위 **Session**으로 돌아가 **Saved Sessions** 칸에 `ubuntu-server01` 입력 → **Save**.
- 다음부터는 `ubuntu-server01` 선택 → **Load** → **Open**으로 바로 접속한다.

---
다음: [07-initial-setting.md](07-initial-setting.md)
