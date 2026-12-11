# 8장 오류와 해결 모음

문서별로 정리했다. 각 문서 맨 위의 "막히면" 링크로 들어온다.

## 01-clone-vm.md

| 상황 | 설명 |
|---|---|
| 복제 메뉴가 회색 | 원본 VM이 켜져 있다. 완전히 끈 뒤 복제한다. |
| 세 VM이 같은 IP를 받음 | 복제 때 MAC 주소를 새로 만들지 않았다. VM 설정 → 네트워크 → 고급 → MAC 주소 옆 새로 고침 버튼으로 바꾼다. |
| 메모리 부족으로 VM이 안 켜짐 | 01은 8192MB이다. 02·03은 설정에서 4096MB 정도로 낮춰도 실습은 된다. PC 메모리 합계를 넘지 않게 한다. |

## 02-network.md

| 상황 | 설명 |
|---|---|
| `/etc/netplan/00-installer-config.yaml`이 빈 파일로 열림 | 이 PC는 파일 이름이 다르다. `ls /etc/netplan/`으로 실제 이름(예: `50-cloud-init.yaml`)을 확인한다. 문서는 고친 명령으로 반영해 두었다(★ 변경). |
| `50-cloud-init.yaml`을 고쳤는데 재부팅하면 원래대로 돌아감 | cloud-init이 다시 덮어쓴다. `sudo vim /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`에 `network: {config: disabled}` 한 줄을 넣는다. (이전 수강생 기록) |
| `Permissions for /etc/netplan/... are too open` 경고 | `sudo chmod 600 /etc/netplan/*.yaml` 후 다시 `sudo netplan apply`. 경고일 뿐 적용은 된다. |
| `netplan apply` 후 `Invalid YAML` | 들여쓰기에 탭이 들어갔거나 칸 수가 어긋났다. 스페이스 2칸 단위로 맞춘다. |
| `ping myserver02`가 `Name or service not known` | `/etc/hosts`에 줄을 안 넣었거나 오타. 세 노드 모두 같은 세 줄이 있어야 한다. |
| 호스트 이름을 바꾼 뒤 `sudo`마다 `unable to resolve host myserver02` | `/etc/hosts`의 `127.0.1.1` 줄이 아직 옛 이름(myserver01)이다. 경고일 뿐 명령은 실행된다. [명령 4]에서 hosts를 고치면 사라진다. |
| `ssh myserver02`에서 `Connection refused` | 02에 ssh 서버가 꺼져 있다. 1장 troubleshooting의 `ssh-keygen -A` + `sudo systemctl restart ssh`를 02에서 실행한다. |

## 03-kernel-containerd-swap.md

| 상황 | 설명 |
|---|---|
| `sysctl: cannot stat /proc/sys/net/bridge/...` | `br_netfilter` 모듈이 안 올라왔다. `sudo modprobe br_netfilter` 후 다시 `sudo sysctl --system`. |
| `containerd: command not found` | 3장 도커 설치를 안 한 VM이다. 복제 원본(01)에 도커가 깔린 상태였는지 확인한다. |
| `config.toml`의 섹션 이름이 문서와 다름 (`[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]`) | 도커 저장소에서 containerd 2.x가 깔리면 설정 파일 형식이 바뀌어 이렇게 보인다. 섹션 이름은 그대로 두고 그 아래 `SystemdCgroup = false`만 `true`로 바꾸면 된다. 버전은 `containerd --version`으로 확인한다. |
| vim에서 `SystemdCgroup`을 못 찾음 | 명령 모드(`Esc`)에서 `/SystemdCgroup` 입력 후 Enter, 다음 결과는 `n`. |
| 재부팅 후 swap이 다시 켜짐 | `/etc/fstab`의 `/swap.img` 줄 앞에 `#`이 안 붙었다. |

## 04-install-k8s.md

| 상황 | 설명 |
|---|---|
| `Version '1.26.5-00' for 'kubelet' was not found` | 저장소(v1.29)와 설치 버전 표기가 맞지 않는다. 문서는 고친 명령으로 반영해 두었다(★ 변경). `apt-cache madison kubelet`으로 받을 수 있는 버전 문자열을 확인할 수 있다. |
| `NO_PUBKEY ...` / 서명 오류 | [명령 2] 첫 두 줄을 다시 실행해 키를 새로 받는다. |
| `kubectl version`에서 `localhost:8080 was refused` | 아직 클러스터가 없어서 나오는 정상 문구이다. |

## 05-master-node.md

| 상황 | 설명 |
|---|---|
| `found multiple CRI endpoints` | 책 흐름대로 `--cri-socket /run/containerd/containerd.sock`를 붙인다. |
| `kubeadm init`이 `[ERROR Swap]` | 03의 swap 끄기를 이 노드에서 안 했다. |
| `kubeadm init`이 `[ERROR FileContent--proc-sys-net-ipv4-ip_forward]` | 03 [명령 2]를 안 했다. |
| `kubeadm init`이 kubelet 대기 중에 멈춤(`timed out waiting for the condition`) | 대부분 containerd의 `SystemdCgroup = true`를 빠뜨린 경우다. 고친 뒤 `sudo kubeadm reset --cri-socket /run/containerd/containerd.sock` 후 다시 init. |
| join 명령을 잃어버림 | 01에서 `kubeadm token create --print-join-command`로 다시 만든다. |
| `kubectl`이 `permission denied` 또는 `localhost:8080 refused` | [명령 4]의 config 복사를 안 했다. |
| calico 파드가 `ImagePullBackOff`, 이벤트에 `429 Too Many Requests` | 도커 허브 익명 다운로드 횟수 제한이다. 시간이 지나면 풀린다. 급하면 이미 받은 노드에서 `sudo ctr -n k8s.io images export calico-images.tar {이미지 이름들}` → 다른 노드로 `scp` → `sudo ctr -n k8s.io images import calico-images.tar`. (이전 수강생 기록) |

## 06-worker-node.md

| 상황 | 설명 |
|---|---|
| join이 `token ... invalid` / `expired` | 토큰 유효기간(24시간)이 지났다. 01에서 `kubeadm token create --print-join-command`. |
| join 후에도 계속 `NotReady` | 그 노드의 calico 파드 상태를 본다: `kubectl get pods -n calico-system -o wide`. 이미지 다운로드 제한이면 05의 429 항목 참고. |
| join이 `[ERROR ...] already exists` | 이전에 join을 시도한 흔적이 있다. 그 노드에서 `sudo kubeadm reset --cri-socket /run/containerd/containerd.sock` 후 다시 join. |
| hello-world가 `ContainerCreating`에서 안 바뀜 | 워커 노드 calico가 아직 준비 중이다. 1\~2분 기다린다. |
