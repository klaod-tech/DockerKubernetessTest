# 03. 커널 모듈, containerd, swap (교재 8.1.6\~8.1.8)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 이 문서의 명령은 **myserver01·02·03 세 대 모두**에서 똑같이 실행한다.

## 핵심 개념
- 쿠버네티스 네트워크(calico)는 리눅스 브리지 트래픽이 iptables를 거치도록 하는 커널 설정이 필요하다.
- containerd(3장에서 도커와 함께 설치됨)가 kubelet과 같은 방식(systemd)으로 자원을 관리하도록 바꾼다.
- kubelet은 swap(디스크를 메모리처럼 쓰는 영역)이 켜져 있으면 실행되지 않으므로 끈다.

---

## [명령 1] [모든 노드] 커널 모듈 등록

```bash
sudo -i
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter
```

- `sudo -i`: root 계정으로 바꾼다. 프롬프트가 `root@myserver01:~#`이 된다.
- `cat <<EOF ... EOF`: 사이의 두 줄을 `k8s.conf` 파일로 저장한다. 재부팅해도 두 모듈이 자동으로 올라온다.
- `modprobe`: 지금 바로 모듈을 커널에 올린다.

## [명령 2] [모든 노드] 네트워크 커널 값 설정

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

- `bridge-nf-call-iptables = 1`: 브리지를 지나는 패킷도 iptables 규칙을 거치게 한다.
- `ip_forward = 1`: 이 노드가 다른 곳으로 패킷을 넘겨줄 수 있게 한다.
- `sysctl --system`: 저장한 값을 재부팅 없이 바로 적용한다.

**▼ 출력값**
```text
* Applying /etc/sysctl.d/k8s.conf ...
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
```

## [명령 3] [모든 노드] root에서 나오기

```bash
exit
```

---

## [명령 4] [모든 노드] containerd 기본 설정 파일 만들기

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
```

- `containerd config default`: containerd의 기본 설정을 화면에 출력한다.
- `| sudo tee ... > /dev/null`: 그 내용을 `config.toml`로 저장하고 화면에는 안 띄운다.

## [명령 5] [모든 노드] SystemdCgroup 켜기

```bash
sudo vim /etc/containerd/config.toml
```

## [파일] /etc/containerd/config.toml (바꿀 부분만)

```toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true
```

- 파일이 길다. vim 명령 모드에서 `/SystemdCgroup` 입력 후 Enter로 찾아간다.
- `false`를 `true`로만 바꾼다. 나머지는 건드리지 않는다.

## [명령 6] [모든 노드] containerd 재시작

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd
```

- `status`에서 `active (running)`이 보이면 정상이다. `q`로 빠져나온다.

**▼ 출력값**
```text
● containerd.service - containerd container runtime
     Active: active (running) since ...
```

---

## [명령 7] [모든 노드] swap 상태 확인

```bash
free -h
cat /proc/swaps
```

**▼ 출력값**
```text
               total        used        free
Swap:          4.0Gi          0B       4.0Gi
Filename        Type    Size     Used  Priority
/swap.img       file    4194300  0     -2
```

## [명령 8] [모든 노드] swap 끄기

```bash
sudo -i
swapoff --all
vim /etc/fstab
```

- `swapoff --all`: 지금 켜진 swap을 모두 끈다(재부팅하면 다시 켜진다).

## [파일] /etc/fstab (마지막 줄)

```text
#/swap.img	none	swap	sw	0	0
```

- 맨 앞에 `#`을 붙여 주석으로 만든다. 재부팅 후에도 swap이 켜지지 않는다.

## [명령 9] [모든 노드] 재부팅 후 확인

```bash
shutdown -r now
```

다시 로그인한 뒤:

```bash
free -h
```

**▼ 출력값**
```text
Swap:             0B          0B          0B
```

---
다음: [04-install-k8s.md](04-install-k8s.md)
