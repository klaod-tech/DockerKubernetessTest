# 모의 실행 기록 (setting 01→04)

> **실제 VM에서 돌린 결과가 아니다.** "1장까지 끝낸 학생(eevee)"이 이 폴더 문서를 그대로 따라 했다고 가정하고, 각 단계에서 나올 화면과 막힐 만한 곳을 적은 기록이다.
> 출력은 예상 화면이다(IP·ID·시간·해시는 사람마다 다르다).
> 실제로 확인한 것: 문서 속 YAML 54개 문법, bash 명령 블록 477개 문법(`bash -n`), 오브젝트 사이 이름·라벨 연결, 헬름 차트 6개 버전과 bitnamilegacy 이미지 존재 여부.

## 판정 요약
| 단계 | 문서 | 판정 | 걸리는 시간(예상) |
|---|---|---|---|
| 1 | 01-docker | 통과 | 10분 |
| 2 | 02-k8s-node | 통과 (경고 2곳) | 30\~40분 |
| 3 | 03-k8s-cluster | 통과 (다운로드 제한 주의) | 20\~30분 |
| 4 | 04-k8s-addons | 통과 | 15분 |

---

## 1단계: 01-docker.md (myserver01)

```text
eevee@myserver01:~$ sudo apt-get install ca-certificates curl gnupg lsb-release
Do you want to continue? [Y/n] y
eevee@myserver01:~$ cat /etc/apt/sources.list.d/docker.list
deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu jammy stable
eevee@myserver01:~$ sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
eevee@myserver01:~$ systemctl status docker
     Active: active (running)
eevee@myserver01:~$ sudo usermod -aG docker $USER
eevee@myserver01:~$ exit
(PuTTY 재접속)
eevee@myserver01:~$ docker run hello-world
Hello from Docker!
```

- 판정: 통과.
- 실수하기 쉬운 곳: `exit` 후 재접속을 빼먹으면 `permission denied while trying to connect to the Docker daemon socket`.

---

## 2단계: 02-k8s-node.md

### VM 복제 (VirtualBox)
- `ubuntu-server01` 끔 → 복제 2번 → 세 대 켬.
- ⚠ 세 대 모두 8192MB라서 PC 메모리가 16GB 이하면 세 번째 VM이 안 켜진다 → 02·03을 4096MB로 낮춤.

### 호스트 이름 (02·03, VirtualBox 창)

```text
eevee@myserver01:~$ sudo hostnamectl set-hostname myserver02
eevee@myserver01:~$ cat /etc/hostname
myserver02
eevee@myserver01:~$ sudo reboot now
```

### 고정 IP (02·03)

```text
eevee@myserver02:~$ ls /etc/netplan/
sudo: unable to resolve host myserver02: Name or service not known
00-installer-config.yaml
eevee@myserver02:~$ sudo vim /etc/netplan/00-installer-config.yaml
eevee@myserver02:~$ sudo netplan apply
eevee@myserver02:~$ ifconfig
        inet 10.0.2.5  netmask 255.255.255.0  broadcast 10.0.2.255
```

- ⚠ `unable to resolve host` 경고: 다음 hosts 단계 전까지 `sudo`마다 나온다. 명령은 실행된다(8장 troubleshooting에 추가함).
- 파일 이름이 `50-cloud-init.yaml`인 PC도 있어서 `ls`로 먼저 확인한다.

### hosts·방화벽 (모든 노드)

```text
eevee@myserver01:~$ ping myserver02
64 bytes from myserver02 (10.0.2.5): icmp_seq=1 ttl=64 time=0.6 ms
eevee@myserver01:~$ ssh myserver02
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
eevee@myserver02:~$ exit
eevee@myserver01:~$ sudo ufw disable
Firewall stopped and disabled on system startup
```

### 커널 설정·containerd·swap (모든 노드)

```text
root@myserver01:~# sudo sysctl --system
* Applying /etc/sysctl.d/k8s.conf ...
net.ipv4.ip_forward = 1
eevee@myserver01:~$ sudo vim /etc/containerd/config.toml     (/SystemdCgroup → true)
eevee@myserver01:~$ sudo systemctl status containerd
     Active: active (running)
eevee@myserver01:~$ free -h          (재부팅 후)
Swap:             0B          0B          0B
```

- ⚠ containerd가 2.x로 깔린 경우 섹션 이름이 `[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]`로 보인다. 그 아래 `SystemdCgroup`만 `true`로 바꾸면 된다(8장 troubleshooting에 추가함).
- 판정: 통과. 노드 3대 × 같은 작업이라 가장 오래 걸린다.

---

## 3단계: 03-k8s-cluster.md

### 설치 (모든 노드)

```text
eevee@myserver01:~$ sudo apt-get install -y kubelet=1.29.15-1.1 kubeadm=1.29.15-1.1 kubectl=1.29.15-1.1
eevee@myserver01:~$ sudo apt-mark hold kubelet kubeadm kubectl
kubelet set on hold.
kubeadm set on hold.
kubectl set on hold.
eevee@myserver01:~$ kubelet --version
Kubernetes v1.29.15
```

### init (01)

```text
root@myserver01:~# kubeadm config images pull --cri-socket /run/containerd/containerd.sock
[config/images] Pulled registry.k8s.io/kube-apiserver:v1.29.15
...
root@myserver01:~# kubeadm init --apiserver-advertise-address=10.0.2.4 --pod-network-cidr=192.168.0.0/16 --cri-socket /run/containerd/containerd.sock
W... detected that the sandbox image "registry.k8s.io/pause:3.8" of the container runtime is inconsistent with that used by kubeadm. It is recommended that using "registry.k8s.io/pause:3.9" as the CRI sandbox image.
Your Kubernetes control-plane has initialized successfully!
kubeadm join 10.0.2.4:6443 --token abcdef.0123456789abcdef \
        --discovery-token-ca-cert-hash sha256:1a2b...9z
```

- sandbox(pause) 버전 경고는 무시해도 된다.
- join 두 줄을 메모장에 복사.

### calico (01)

```text
eevee@myserver01:~$ watch kubectl get pods -n calico-system
calico-kube-controllers-...   1/1   Running
calico-node-...               1/1   Running
calico-typha-...              1/1   Running
csi-node-driver-...           2/2   Running
eevee@myserver01:~$ kubectl get node -o wide
myserver01   Ready    control-plane   5m   v1.29.15   10.0.2.4
```

- ⚠ 같은 공용 IP(학교망)에서 여러 명이 동시에 받으면 `ErrImagePull ... 429 Too Many Requests`가 날 수 있다. 몇 분 뒤 파드를 지우면 다시 받는다.

### join (02·03) → 확인 (01)

```text
root@myserver02:~# kubeadm join 10.0.2.4:6443 --token ... --discovery-token-ca-cert-hash sha256:... --cri-socket /run/containerd/containerd.sock
This node has joined the cluster
eevee@myserver01:~$ kubectl get nodes
myserver01   Ready    control-plane   20m   v1.29.15
myserver02   Ready    <none>          3m    v1.29.15
myserver03   Ready    <none>          2m    v1.29.15
eevee@myserver01:~$ kubectl run hello-world --image=hello-world --restart=Never
eevee@myserver01:~$ kubectl get pod
hello-world   0/1   Completed   0   15s
```

- 판정: 통과.

---

## 4단계: 04-k8s-addons.md (01)

```text
eevee@myserver01:~/work/app/helm$ ./get_helm.sh
helm installed into /usr/local/bin/helm
eevee@myserver01:~/work/app/nginx-ingress-controller$ helm pull bitnami/nginx-ingress-controller --version 9.9.2
eevee@myserver01:~/work/app/nginx-ingress-controller$ ls
nginx-ingress-controller-9.9.2.tgz
...helm install ... --version 9.9.2 ... --set image.repository=bitnamilegacy/nginx-ingress-controller ...
STATUS: deployed
CHART VERSION: 9.9.2
eevee@myserver01:~$ kubectl get pods -n mynginx
nginx-ingress-controller-1765...-7c9d...           1/1   Running
nginx-ingress-controller-1765...-default-backend   1/1   Running
eevee@myserver01:~$ kubectl get configmap kube-proxy -n kube-system -o yaml | grep strictARP
    strictARP: true
...helm install ... metallb/metallb --version 0.13.12 ...
STATUS: deployed
eevee@myserver01:~/work/app/metallb/metallb-0.13.12$ kubectl apply -f my-config.yaml
Error from server (InternalError): ... failed calling webhook "ipaddresspoolvalidationwebhook.metallb.io" ...
eevee@myserver01:~/work/app/metallb/metallb-0.13.12$ kubectl delete validatingwebhookconfigurations metallb-webhook-configuration
eevee@myserver01:~/work/app/metallb/metallb-0.13.12$ kubectl apply -f my-config.yaml
ipaddresspool.metallb.io/my-metallb-config created
l2advertisement.metallb.io/my-metallb-config created
eevee@myserver01:~$ kubectl get svc -n mynginx
nginx-ingress-controller-1765...   LoadBalancer   10.98.x.x   10.0.2.20   80:3xxxx/TCP,443:3xxxx/TCP
```

- 확인된 사실: 9.9.2 차트가 쓰는 이미지 `bitnamilegacy/nginx-ingress-controller:1.9.3-debian-11-r0`, `bitnamilegacy/nginx:1.25.2-debian-11-r47`는 Docker Hub에 있다.
- `--set global.security.allowInsecureImages=true`는 9.9.2 차트에는 없는 설정이라 아무 효과가 없다(오류도 안 난다). 최신 차트를 쓰게 될 때를 위해 남겨 둔 줄이다.
- webhook 오류는 책에서도 나오는 정상 흐름이다.
- 판정: 통과. 브라우저 `127.0.0.1:2000` → `404 Not Found`(nginx)면 끝.

---

## 최종 확인표 (모의 결과)
| 명령 | 결과 |
|---|---|
| `docker run hello-world` | `Hello from Docker!` |
| `kubectl get nodes` | 3대 `Ready` |
| `kubectl get pods -n calico-system` | 모두 `Running` |
| `helm ls -A` | `mynginx` 1개, `mymetallb` 1개 `deployed` |
| `kubectl get svc -n mynginx` | EXTERNAL-IP `10.0.2.20` |
