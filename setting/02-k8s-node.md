# 02. 쿠버네티스 노드 준비 (교재 8.1)

> 설명·출력값: [../chapter8/01-clone-vm.md](../chapter8/01-clone-vm.md), [02-network.md](../chapter8/02-network.md), [03-kernel-containerd-swap.md](../chapter8/03-kernel-containerd-swap.md) / 막히면 [../chapter8/troubleshooting.md](../chapter8/troubleshooting.md)
> 01(도커 세팅)이 끝난 myserver01을 복제해서 시작한다.

| VM 이름 | 호스트 이름 | IP |
|---|---|---|
| ubuntu-server01 | myserver01 | 10.0.2.4 (DHCP 그대로) |
| ubuntu-server02 | myserver02 | 10.0.2.5 |
| ubuntu-server03 | myserver03 | 10.0.2.6 |

---

## [단계 1] VM 복제 (8.1.1)
- `ubuntu-server01` 끄기 → 오른쪽 클릭 → **복제**.
- 이름 `ubuntu-server02`, MAC 주소 정책 **모든 네트워크 어댑터의 새 MAC 주소 생성**, **완전한 복제**.
- 같은 방법으로 `ubuntu-server03`.
- 세 VM 모두 켠다.

## [명령 1] [02]·[03] 호스트 이름 (8.1.2)
VirtualBox 창에서 각각 로그인해서 실행한다.

```bash
sudo hostnamectl set-hostname myserver02
cat /etc/hostname
sudo reboot now
```

- myserver03에서는 `myserver03`으로 바꿔 실행한다.

## [명령 2] [02]·[03] 고정 IP (8.1.3)

```bash
ls /etc/netplan/  # ★ 변경 (책: 없음)
sudo vim /etc/netplan/{ls로 확인한 파일 이름}  # ★ 변경 (책: sudo vim /etc/netplan/00-installer-config.yaml)
```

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

```bash
sudo netplan apply
ifconfig
```

- myserver03은 `addresses: [10.0.2.6/24]`.

## [명령 3] [모든 노드] hosts 파일 (8.1.4)

```bash
sudo vim /etc/hosts
```

```text
127.0.0.1 localhost
127.0.1.1 myserver01
10.0.2.4 myserver01
10.0.2.5 myserver02
10.0.2.6 myserver03
```

- `127.0.1.1` 줄만 노드마다 자기 이름으로 바꾼다.
- 확인: myserver01에서 `ping myserver02`, `ssh myserver02` → `exit`.

## [명령 4] [모든 노드] 방화벽 끄기 (8.1.5)

```bash
sudo ufw disable
sudo ufw status
```

## [명령 5] [모든 노드] 커널 모듈·sysctl (8.1.6)

```bash
sudo -i
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
exit
```

## [명령 6] [모든 노드] containerd 설정 (8.1.7)

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo vim /etc/containerd/config.toml
```

```toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true
```

- vim에서 `/SystemdCgroup`으로 찾아 `false` → `true`.

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd
```

## [명령 7] [모든 노드] swap 끄기 (8.1.8)

```bash
sudo -i
swapoff --all
vim /etc/fstab
```

```text
#/swap.img	none	swap	sw	0	0
```

```bash
shutdown -r now
```

- 다시 접속 후 `free -h`의 Swap이 `0B`이면 된다.

---
다음: [03-k8s-cluster.md](03-k8s-cluster.md)
