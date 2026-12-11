# 05. 마스터 노드 설정 (교재 8.2.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 이 문서는 **myserver01에서만** 실행한다.

## 핵심 개념
- `kubeadm init`: 이 노드를 컨트롤 플레인으로 만들고 클러스터를 새로 만든다. 끝나면 워커 노드가 붙을 때 쓸 `kubeadm join ...` 명령이 출력된다.
- `$HOME/.kube/config`: kubectl이 어느 클러스터에 어떤 권한으로 접속할지 적힌 파일. 일반 사용자(eevee)도 kubectl을 쓰려면 복사해 둔다.
- calico: 파드끼리 통신하게 해 주는 네트워크 플러그인(CNI). 설치 전에는 노드가 `NotReady`이다.

---

## [명령 1] [01] 인증서·이미지 목록 확인

```bash
kubeadm certs check-expiration
kubeadm config images list
```

- `certs check-expiration`: 클러스터 인증서 만료일을 본다. 아직 클러스터가 없어서 비어 있거나 권한·파일 없음 경고가 나와도 괜찮다.
- `config images list`: 컨트롤 플레인에 필요한 이미지 목록을 보여 준다.

**▼ 출력값**
```text
registry.k8s.io/kube-apiserver:v1.29.15
registry.k8s.io/kube-controller-manager:v1.29.15
registry.k8s.io/kube-scheduler:v1.29.15
registry.k8s.io/kube-proxy:v1.29.15
registry.k8s.io/coredns/coredns:v1.11.1
registry.k8s.io/pause:3.9
registry.k8s.io/etcd:3.5.16-0
```

## [명령 2] [01] 이미지 미리 받기

```bash
sudo -i
kubeadm config images pull
```

- 도커와 containerd가 함께 깔려 있어서 아래처럼 "소켓이 여러 개"라는 오류가 난다. 다음 명령으로 containerd를 지정한다.

**▼ 출력값**
```text
found multiple CRI endpoints on the host. Please define which one do you wish to use by setting the 'criSocket' field in the kubeadm configuration file: ...
```

```bash
kubeadm config images pull --cri-socket /run/containerd/containerd.sock
```

- `--cri-socket`: kubeadm이 사용할 컨테이너 런타임(containerd)의 접속 경로를 직접 알려 준다.

## [명령 3] [01] 클러스터 만들기

```bash
kubeadm init --apiserver-advertise-address=10.0.2.4 --pod-network-cidr=192.168.0.0/16 --cri-socket /run/containerd/containerd.sock
```

- `--apiserver-advertise-address`: 다른 노드가 접속할 마스터 노드 IP.
- `--pod-network-cidr`: 파드에게 나눠 줄 IP 범위. calico 기본값과 맞춘 값이다.
- 마지막에 나오는 `kubeadm join ...` 두 줄을 **메모장에 복사해 둔다**. 06 문서에서 쓴다.

**▼ 출력값**
```text
Your Kubernetes control-plane has initialized successfully!
...
kubeadm join 10.0.2.4:6443 --token abcdef.0123456789abcdef \
        --discovery-token-ca-cert-hash sha256:1234...abcd
```

## [명령 4] [01] kubectl 설정 복사

```bash
exit
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

- `exit`: root에서 나와 eevee로 돌아온다.
- `cp ... admin.conf`: 관리자 접속 정보를 내 홈의 `.kube/config`로 복사한다.
- `chown`: 복사한 파일의 주인을 eevee로 바꾼다. 이제 `sudo` 없이 kubectl을 쓸 수 있다.

---

## [명령 5] [01] calico 설치

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.3/manifests/tigera-operator.yaml
curl https://raw.githubusercontent.com/projectcalico/calico/v3.26.3/manifests/custom-resources.yaml -O
kubectl create -f custom-resources.yaml
```

- 첫 줄: calico를 설치·관리해 줄 operator를 만든다.
- 둘째 줄: calico 설정 파일을 현재 폴더에 내려받는다(`-O`: 원래 파일 이름으로 저장).
- 셋째 줄: 그 설정으로 calico를 설치한다. 파드 IP 범위 기본값이 `192.168.0.0/16`이라 [명령 3]과 맞는다.

## [명령 6] [01] calico 파드 기다리기

```bash
watch kubectl get pods -n calico-system
```

- 2초마다 화면이 새로 고쳐진다. 모두 `Running`이 되면 `Ctrl + C`로 나온다(몇 분 걸린다).

**▼ 출력값**
```text
NAME                                       READY   STATUS    RESTARTS   AGE
calico-kube-controllers-7d6d5f9c8-abcde    1/1     Running   0          3m
calico-node-fghij                          1/1     Running   0          3m
calico-typha-6b9c7d8f5-klmno               1/1     Running   0          3m
csi-node-driver-pqrst                      2/2     Running   0          3m
```

## [명령 7] [01] 노드 상태 확인

```bash
kubectl get node -o wide
```

**▼ 출력값**
```text
NAME         STATUS   ROLES           AGE   VERSION    INTERNAL-IP
myserver01   Ready    control-plane   10m   v1.29.15   10.0.2.4
```

## [명령 8] [01] (참고) 마스터 노드에도 파드를 올리고 싶을 때

```bash
kubectl describe node myserver01 | grep Taints
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

- 마스터 노드에는 기본으로 "일반 파드 금지" 표시(taint)가 붙어 있다.
- 둘째 줄 끝의 `-`는 그 표시를 **지운다**는 뜻이다. 워커 노드를 붙일 거라면 실행하지 않아도 된다.

---
다음: [06-worker-node.md](06-worker-node.md)
