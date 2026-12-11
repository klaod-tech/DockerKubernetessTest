# 02. 고정 IP, hosts 파일, 방화벽 (교재 8.1.3\~8.1.5)

> 막히면 [troubleshooting.md](troubleshooting.md)

## 핵심 개념
- 쿠버네티스 노드끼리는 서로의 IP를 기억해서 통신한다. IP가 바뀌면 클러스터가 깨지므로 **워커 노드 IP를 고정**한다.
- `/etc/hosts`에 이름과 IP를 적어 두면 `myserver02`처럼 이름으로 접속할 수 있다.
- 실습 편의를 위해 방화벽(ufw)을 끈다.

---

## [명령 1] [02] 네트워크 설정 파일 열기

```bash
ls /etc/netplan/  # ★ 변경 (책: 없음)
sudo vim /etc/netplan/{ls로 확인한 파일 이름}  # ★ 변경 (책: sudo vim /etc/netplan/00-installer-config.yaml)
```

## [파일] /etc/netplan/{ls로 확인한 파일 이름} (myserver02)

```yaml
network:
  ethernets:
    enp0s3:
      addresses: [10.0.2.5/24]
      routes:
        - to: default
          via: 10.0.2.1
      nameservers:
        addresses: [8.8.8.8]
  version: 2
```

- `ls /etc/netplan/`: 파일 이름이 `00-installer-config.yaml`(책) 또는 `50-cloud-init.yaml`인 PC가 있다. 나온 이름 그대로 연다.
- `addresses: [10.0.2.5/24]`: 이 노드가 쓸 고정 IP. DHCP(`dhcp4: true`) 줄이 있으면 이 줄로 바꾼다.
- `routes ... via: 10.0.2.1`: 밖으로 나가는 길(게이트웨이). NAT 네트워크의 기본 게이트웨이이다.
- `nameservers`: 도메인 이름을 IP로 바꿔 줄 DNS 서버(구글 8.8.8.8).
- 들여쓰기는 **스페이스**로만 한다. 탭이 들어가면 적용 단계에서 오류가 난다.

## [명령 2] [02] 설정 적용과 확인

```bash
sudo netplan apply
ifconfig
```

**▼ 출력값**
```text
enp0s3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.0.2.5  netmask 255.255.255.0  broadcast 10.0.2.255
```

## [명령 3] [03] 같은 작업 (IP만 10.0.2.6)

```bash
ls /etc/netplan/  # ★ 변경 (책: 없음)
sudo vim /etc/netplan/{ls로 확인한 파일 이름}  # ★ 변경 (책: sudo vim /etc/netplan/00-installer-config.yaml)
```

```yaml
network:
  ethernets:
    enp0s3:
      addresses: [10.0.2.6/24]
      routes:
        - to: default
          via: 10.0.2.1
      nameservers:
        addresses: [8.8.8.8]
  version: 2
```

```bash
sudo netplan apply
ifconfig
```

- myserver01은 1장 설정(`dhcp4: true`, 10.0.2.4) 그대로 둔다.

---

## [명령 4] [모든 노드] hosts 파일 수정

```bash
sudo vim /etc/hosts
```

## [파일] /etc/hosts (myserver01 예시)

```text
127.0.0.1 localhost
127.0.1.1 myserver01
10.0.2.4 myserver01
10.0.2.5 myserver02
10.0.2.6 myserver03
```

- `127.0.1.1` 줄의 이름은 **그 노드 자신의 이름**으로 적는다(02에서는 `myserver02`, 03에서는 `myserver03`).
- 아래 세 줄은 세 노드 모두 똑같이 넣는다.

## [명령 5] [01] 이름으로 통신 확인

```bash
ping myserver02
ssh myserver02
exit
```

- `ping`은 `Ctrl + C`로 멈춘다.
- `ssh myserver02`: 처음 접속하면 `yes` 입력 후 비밀번호를 넣는다. 들어가면 프롬프트가 `eevee@myserver02`로 바뀐다.

**▼ 출력값**
```text
64 bytes from myserver02 (10.0.2.5): icmp_seq=1 ttl=64 time=0.8 ms
eevee@myserver02:~$
```

---

## [명령 6] [모든 노드] 방화벽 끄기

```bash
sudo ufw status
sudo ufw disable
sudo ufw status
```

**▼ 출력값**
```text
Status: inactive
```

---
다음: [03-kernel-containerd-swap.md](03-kernel-containerd-swap.md)
