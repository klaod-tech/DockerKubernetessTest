# 05. 가상머신 네트워크 환경 설정하기 (교재 1.5)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 참고용: 이 PC에는 이미 설정되어 있다.

## 핵심 개념
- **NAT 네트워크**: 여러 가상머신이 같은 내부망(예: `10.0.2.0/24`)에 묶여 서로 통신하고, 인터넷도 쓸 수 있게 한다. 쿠버네티스 실습에서 가상머신을 여러 대 쓸 때 필요하다.
- **DHCP**: 가상머신에 IP를 자동으로 나눠 준다.
- **포트 포워딩**: 윈도우(호스트)의 22번 포트로 들어온 접속을 가상머신(게스트)의 22번(SSH)으로 넘긴다. 그래서 PuTTY에서 `127.0.0.1`로 접속할 수 있다.

---

## [명령 1] 가상머신 끄기

```bash
sudo poweroff
```

- 가상머신 전원을 끈다. 네트워크 설정은 꺼진 상태에서 바꾼다.
- VirtualBox 창에서 **닫기 → 시스템 전원 끄기**를 해도 된다.

## [단계 1] NAT 네트워크 만들기
- VirtualBox 왼쪽 위 **도구(Tools)** → **네트워크(Network)** → **NAT Networks** 탭.
- 목록 칸에서 우클릭 → **만들기(Create)**. 이름은 기본값(`NatNetwork`), IPv4 Prefix는 `10.0.2.0/24`.
- 아래 **General Options**에서 **Enable DHCP**가 체크되어 있는지 확인(안 되어 있으면 체크) → **적용(Apply)**.

## [단계 2] 가상머신을 NAT 네트워크에 연결
- `ubuntu-server01` 선택 → **설정** → **네트워크** → **어댑터 1**.
- 다음에 연결됨(Attached to): **NAT 네트워크(NAT Network)**, 이름: `NatNetwork` → **확인**.

## [단계 3] 가상머신 켜고 새 IP 확인
- `ubuntu-server01` **시작** → `eevee` / `1234`로 로그인.

```bash
ifconfig
```

- NAT 네트워크로 바뀌어 IP가 달라진다. `enp0s3`의 `inet` 값을 적어 둔다.

**▼ 출력값 (일부)**
```
enp0s3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.0.2.4  netmask 255.255.255.0  broadcast 10.0.2.255
```
- `10.0.2.4`는 예시이다. **내 화면의 값**을 [단계 4]의 게스트 IP에 쓴다.

## [단계 4] 포트 포워딩
- **도구** → **네트워크** → **NAT Networks** → `NatNetwork` 선택 → 아래 **Port Forwarding** 탭 → 오른쪽 **+** (규칙 추가).

| 칸 | 값 |
|---|---|
| 이름(Name) | `ssh` (아무 이름) |
| 프로토콜(Protocol) | TCP |
| 호스트 IP(Host IP) | 비워 둠 (또는 `127.0.0.1`) |
| 호스트 포트(Host Port) | `22` |
| 게스트 IP(Guest IP) | [단계 3]에서 본 IP (예: `10.0.2.4`) |
| 게스트 포트(Guest Port) | `22` |

- **적용(Apply)** 을 누른다.

---
다음: [06-putty.md](06-putty.md)
