# 1장 오류와 해결 모음

문서별로 정리했다. 각 문서 맨 위의 "막히면" 링크로 들어온다.

## 00-check.md (설치된 환경 확인)

| 상황 | 설명 |
|---|---|
| PuTTY `Network error: Connection refused` | 가상머신이 꺼져 있거나 아직 부팅 중이다. 로그인 화면이 나온 뒤 다시 접속한다. |
| PuTTY `Connection timed out` | 포트 포워딩의 게스트 IP와 가상머신 IP(`ifconfig`)가 다를 수 있다. 05 [단계 4]에서 게스트 IP를 고친다. |
| `ls`에 `work`가 없음 | 07의 `mkdir work`를 한다. |

## 03-create-vm.md (1.3 가상머신 생성)

| 상황 | 설명 |
|---|---|
| 디스크 100GB가 부담됨 | 동적 할당(Pre-allocate 체크 해제)이면 실제 쓴 만큼만 차지한다. 1\~6장 도커 실습만 하면 실제 사용량은 대략 10\~20GB이다. |
| 메모리를 8192MB로 못 줌 | PC 메모리가 16GB 미만이면 4096MB 등으로 줄인다. 초록 구간 안이면 된다. |
| 64-bit 버전이 목록에 없음 | BIOS에서 가상화(Intel VT-x / AMD-V)가 꺼져 있다. BIOS에서 켠다. |

## 04-install-ubuntu.md (1.4 우분투 설치)

| 상황 | 설명 |
|---|---|
| `Unable to locate package net-tools` | 패키지 목록이 비어 있다. 문서 명령처럼 `sudo apt update`를 먼저 해야 한다. |
| `Failed to fetch ... 404 Not Found` | 패키지 목록이 오래되어 저장소에 없는 옛 파일을 찾는 경우이다. `sudo apt update` 후 다시 설치한다. |
| 설치 막바지에 `curtin curthooks` / `ProblemType: Bug`로 설치가 멈춤 | 설치 중 업데이트를 받다가 네트워크가 늦거나 끊겨서 생긴다. 아래 "네트워크를 끊고 설치하는 방법"으로 다시 설치한다. |
| 설치 중 네트워크를 끊고 설치하는 방법 | 설치 전에 설정 → 네트워크 → 어댑터 1을 "연결하지 않음"으로 두면 미러 확인·업데이트 단계를 건너뛰어 설치가 빨라진다. 설치가 끝나면 끄고 어댑터를 NAT 네트워크로 바꾼다(05). 이렇게 설치하면 패키지 목록이 비어 있으므로 04 [명령 1]의 `sudo apt update`가 꼭 필요하다. |
| Reboot Now 후 화면이 멈춤 | 설치 CD를 빼라는 메시지가 가려진 경우가 많다. Enter를 몇 번 누른다. |
| 비밀번호를 입력해도 안 보임 | 리눅스는 비밀번호를 화면에 표시하지 않는다. 그대로 입력하고 Enter. |

## 05-network.md (1.5 네트워크)

| 상황 | 설명 |
|---|---|
| NAT 네트워크로 바꿨는데 IP가 안 잡힘 | Enable DHCP가 꺼져 있다. 체크하고 가상머신을 재부팅한다. |
| IP가 재부팅마다 바뀜 | DHCP로 받기 때문이다. 바뀌면 포트 포워딩의 게스트 IP도 바꾼다. |

## 06-putty.md (1.6 PuTTY)

| 상황 | 설명 |
|---|---|
| 호스트 포트 22가 이미 사용 중 | 윈도우에 OpenSSH 서버가 켜져 있으면 22번이 겹친다. 호스트 포트를 `2222` 등으로 바꾸고 PuTTY Port도 같은 값으로 쓴다. |
| `WARNING - POTENTIAL SECURITY BREACH!` | 가상머신을 새로 설치해 서버 키가 바뀐 경우이다. 내 가상머신이 맞으면 **Accept**. |

## 08-vim-linux.md (1.8 vim)

| 상황 | 설명 |
|---|---|
| 글자를 쳐도 입력이 안 되고 이상하게 동작 | NORMAL 모드이다. `i`를 눌러 INSERT 모드로 바꾼다. |
| `E37: No write since last change` | 저장하지 않고 `:q`를 했다. 저장하려면 `:wq`, 버리려면 `:q!`. |
| 한글 키보드라 `:`가 안 눌림 | 한/영 키로 영문 상태로 바꾼 뒤 Shift + ;. |

## 네트워크를 끊고 설치한 뒤 인터넷이 안 될 때 (04\~05)

| 상황 | 설명 |
|---|---|
| `ping -c 4 google.com`이 `Temporary failure in name resolution` | 오프라인 설치로 `enp0s3`가 꺼져 있거나 IP가 없다. 아래 [복구 1]을 한다. |
| 재부팅할 때마다 다시 인터넷이 끊김 | 네트워크 설정 파일에 DHCP가 빠져 있다. 아래 [복구 2]를 한다. |
| PuTTY 접속이 거부되고 `systemctl status ssh`가 실패 | SSH 서버 키가 만들어지지 않았다. 아래 [복구 3]을 한다. |

**[복구 1] 네트워크 장치 켜고 IP 받기** (VirtualBox 창에서, 어댑터를 NAT 네트워크로 다시 연결한 뒤)

```bash
ip a
sudo ip link set dev enp0s3 up
sudo dhclient enp0s3
ping -c 4 google.com
```

- `ip link set dev enp0s3 up`: 꺼진 네트워크 장치를 켠다. `dhclient enp0s3`: DHCP로 IP를 받아 온다.

**[복구 2] 재부팅해도 유지되게 설정**

```bash
ls /etc/netplan/
sudo vim /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

```bash
sudo netplan apply
```

- 파일 이름은 `ls` 결과에 나온 것을 쓴다(예: `50-cloud-init.yaml`). 들여쓰기는 띄어쓰기로.
- IP가 바뀌면 VirtualBox 포트 포워딩의 게스트 IP도 바꾼다.

**[복구 3] SSH 서버 키 다시 만들기**

```bash
sudo ssh-keygen -A
sudo systemctl restart ssh
sudo systemctl status ssh
```
