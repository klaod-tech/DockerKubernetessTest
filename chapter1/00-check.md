# 00. 이미 설치된 실습 환경 확인 (실제로 할 것)

> 이 PC에는 우분투 이미지·VirtualBox·PuTTY가 이미 준비되어 있다. 새로 설치하지 않고 **켜지는지, 접속되는지만** 확인한다.
> 막히면 [troubleshooting.md](troubleshooting.md). 처음부터 다시 만들어야 하면 [01-ubuntu-image.md](01-ubuntu-image.md)부터 본다.

## 체크리스트
| 항목 | 확인 방법 | 다시 만들 때 |
|---|---|---|
| VirtualBox | 시작 메뉴에서 **Oracle VirtualBox**가 열리는지 | [02-virtualbox.md](02-virtualbox.md) |
| 가상머신 | 왼쪽 목록에 `ubuntu-server01`이 있는지 | [03-create-vm.md](03-create-vm.md), [04-install-ubuntu.md](04-install-ubuntu.md) |
| NAT 네트워크·포트 포워딩 | 도구 → 네트워크 → NAT Networks에 네트워크와 22번 규칙이 있는지 | [05-network.md](05-network.md) |
| PuTTY | 저장 세션 `ubuntu-server01`이 있는지 | [06-putty.md](06-putty.md) |

---

## [단계 1] [윈도우] 가상머신 켜기
- VirtualBox에서 `ubuntu-server01` 선택 → **시작(Start)**.
- 로그인 화면(`myserver01 login:`)이 나올 때까지 기다린다. 이 창에서 로그인하지 않아도 된다.

## [단계 2] [윈도우] PuTTY로 접속
- PuTTY 실행 → Saved Sessions에서 `ubuntu-server01` 선택 → **Load** → **Open**.
- `login as:` → `eevee`, `password:` → `1234` (입력해도 화면에 안 보이는 것이 정상).

## [명령 1] [server1] 계정·서버 이름 확인

```bash
whoami
hostname
```

- `whoami`: 지금 로그인한 사용자 이름을 출력한다.
- `hostname`: 서버 이름을 출력한다.

**▼ 출력값**
```
eevee
myserver01
```

## [명령 2] [server1] 우분투 버전 확인

```bash
cat /etc/os-release | grep PRETTY_NAME
```

- `cat /etc/os-release`: 운영체제 정보 파일을 출력한다.
- `| grep PRETTY_NAME`: 그중 이름 줄만 골라 보여 준다.

**▼ 출력값**
```
PRETTY_NAME="Ubuntu 22.04.3 LTS"
```
- 업데이트를 했다면 `22.04.5` 등 뒷자리가 다를 수 있다. 22.04면 된다.

## [명령 3] [server1] IP 주소와 SSH 확인

```bash
ifconfig
sudo systemctl status ssh
```

- `ifconfig`: 네트워크 장치별 IP를 보여 준다. `enp0s3`의 `inet` 값이 가상머신 IP이다.
- `sudo systemctl status ssh`: SSH 서버 상태를 본다. 비밀번호를 물으면 `1234`. `q`로 빠져나온다.

**▼ 출력값 (일부)**
```
enp0s3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.0.2.4  netmask 255.255.255.0  broadcast 10.0.2.255
...
     Active: active (running)
```
- IP(`10.0.2.4`)는 PC마다 다를 수 있다. 포트 포워딩의 **게스트 IP와 같아야** PuTTY 접속이 된다.

## [명령 4] [server1] 작업 폴더 확인

```bash
ls
```

- 홈 폴더(`~`)의 목록을 본다. `work`가 있어야 한다.

**▼ 출력값**
```
work
```
- 없으면 [07-initial-setting.md](07-initial-setting.md)의 `mkdir work`를 한다.

---
다음: [../chapter2/README.md](../chapter2/README.md) (처음부터 만들 때는 [01-ubuntu-image.md](01-ubuntu-image.md))
