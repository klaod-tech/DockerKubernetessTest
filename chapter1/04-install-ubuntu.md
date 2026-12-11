# 04. 가상머신에 우분투 설치하기 (교재 1.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 참고용: 이 PC에는 이미 설치되어 있다.

## 핵심 개념
- 가상 CD로 넣은 이미지로 부팅해 우분투 서버를 설치한다. 설치 화면은 **키보드(방향키·Tab·Enter·Space)** 로 조작한다.
- 설치 중에 **OpenSSH server**를 같이 설치해야 나중에 PuTTY(SSH)로 접속할 수 있다.

---

## [단계 1] 가상머신 시작
- `ubuntu-server01` 선택 → **시작(Start)**.
- 가상머신 창 왼쪽 위 **보기(View)** → **크기 조정 모드(Scaled Mode)** 를 켜면 창 크기에 맞춰 화면이 커진다.
- 부팅 메뉴에서 **Try or Install Ubuntu Server** 선택 → Enter.

## [단계 2] 언어
- **English** → Enter.

## [단계 3] 키보드
- Layout: **Korean** → **Done**.

## [단계 4] 나머지 기본값
- 설치 종류, 네트워크, 프록시, 미러, 디스크(저장소) 설정 화면은 **바꾸지 않고 계속 Done**.
- 디스크를 지운다는 확인 창(`Confirm destructive action`)이 나오면 **Continue**. 가상 디스크만 지워지므로 괜찮다.

## [단계 5] 계정 정보 (Profile setup)
| 칸 | 값 |
|---|---|
| Your name | `pikachu` |
| Your server's name | `myserver01` |
| Pick a username | `eevee` |
| Choose a password / Confirm | `1234` |

- 실습용 비밀번호이다. 외부에 공개되는 서버에서는 쓰지 않는다.

## [단계 6] Ubuntu Pro 업그레이드
- **Skip for now** → **Continue**.

## [단계 7] SSH 설정
- **Install OpenSSH server** 에서 **Space(또는 Enter)** 를 눌러 `[X]` 표시 → **Done**.
- 다음 화면(추가 패키지 Featured Server Snaps)은 아무것도 고르지 않고 **Done**.

## [단계 8] 재부팅
- 설치가 끝나면 **Reboot Now**가 활성화된다 → 선택.
- 화면이 멈춘 것처럼 보이거나 `Please remove the installation medium, then press ENTER`가 나오면 **Enter**를 몇 번 누른다.

## [단계 9] 로그인
- `myserver01 login:` → `eevee`, `Password:` → `1234`.
- 비밀번호는 입력해도 화면에 표시되지 않는다.

## [명령 1] net-tools 설치

```bash
sudo apt update && sudo apt install net-tools  # ★ 변경 (책: sudo apt install net-tools)
```

- `sudo`: 관리자 권한으로 실행한다. 처음에 비밀번호(`1234`)를 묻는다.
- `apt update`: 설치할 수 있는 패키지 목록을 최신으로 받아 온다. 목록이 비었거나 오래되면 설치가 실패하므로 먼저 한다.
- `&&`: 앞 명령이 성공했을 때만 뒤 명령을 실행한다.
- `apt install net-tools`: `ifconfig` 명령이 들어 있는 패키지를 설치한다.
- `Do you want to continue? [Y/n]`이 나오면 `y` → Enter.

## [명령 2] IP 주소 확인

```bash
ifconfig
```

- `enp0s3`의 `inet` 값이 가상머신 IP이다. 이 단계(기본 NAT)에서는 보통 `10.0.2.15`이다.

**▼ 출력값 (일부)**
```
enp0s3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.0.2.15  netmask 255.255.255.0  broadcast 10.0.2.255
```

## [명령 3] SSH 서버 확인

```bash
sudo systemctl status ssh
```

- `systemctl status ssh`: SSH 서버가 실행 중인지 본다. `q`로 빠져나온다.

**▼ 출력값 (일부)**
```
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enabled)
     Active: active (running)
```
- `active (running)`이면 작동 중이다.

---
다음: [05-network.md](05-network.md)
