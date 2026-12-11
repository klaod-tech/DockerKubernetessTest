# 03. 쿠버네티스 설치와 클러스터 구성 (교재 8.2)

> 설명·출력값: [../chapter8/04-install-k8s.md](../chapter8/04-install-k8s.md), [05-master-node.md](../chapter8/05-master-node.md), [06-worker-node.md](../chapter8/06-worker-node.md) / 막히면 [../chapter8/troubleshooting.md](../chapter8/troubleshooting.md)

---

## [명령 1] [모든 노드] kubelet·kubeadm·kubectl 설치 (8.2.1)

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl
sudo mkdir -p /etc/apt/keyrings
sudo curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet=1.29.15-1.1 kubeadm=1.29.15-1.1 kubectl=1.29.15-1.1  # ★ 변경 (책: kubelet=1.26.5-00 kubeadm=1.26.5-00 kubectl=1.26.5-00)
sudo apt-mark hold kubelet kubeadm kubectl
kubelet --version
kubeadm version
```

## [명령 2] [01] 이미지 받기와 클러스터 만들기 (8.2.2)

```bash
kubeadm config images list
sudo -i
kubeadm config images pull --cri-socket /run/containerd/containerd.sock
kubeadm init --apiserver-advertise-address=10.0.2.4 --pod-network-cidr=192.168.0.0/16 --cri-socket /run/containerd/containerd.sock
```

- 마지막에 나오는 `kubeadm join ...` 두 줄을 **메모장에 복사**한다.

## [명령 3] [01] kubectl 설정

```bash
exit
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## [명령 4] [01] calico 설치

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.3/manifests/tigera-operator.yaml
curl https://raw.githubusercontent.com/projectcalico/calico/v3.26.3/manifests/custom-resources.yaml -O
kubectl create -f custom-resources.yaml
watch kubectl get pods -n calico-system
```

- 모두 `Running`이 되면 `Ctrl + C`. 이어서 `kubectl get node -o wide`로 myserver01 `Ready` 확인.

## [명령 5] [02]·[03] 워커 노드 연결 (8.2.3)

```bash
mkdir -p $HOME/.kube
scp -p eevee@10.0.2.4:~/.kube/config ~/.kube/config
sudo -i
kubeadm join 10.0.2.4:6443 --token vfz6ym.26ddrc6codgj5fqx --discovery-token-ca-cert-hash sha256:c393cba1a38208be852a2059e93e0b57ff981c2f6f4eaac3b8d23502c2d4cc7e --cri-socket /run/containerd/containerd.sock
exit
```

> 이 PC 클러스터(2026-12-11 init)의 실제 값이다. **해시는 클러스터를 다시 `kubeadm init`하지 않는 한 그대로**지만, **토큰은 24시간 뒤(2026-12-12 오전 11시쯤) 만료**된다. 그 뒤에 노드를 다시 붙여야 하면 myserver01에서 `sudo kubeadm token create --print-join-command`로 새 토큰을 받는다.


- join 명령을 잃어버렸으면 myserver01에서 `kubeadm token create --print-join-command`.

## [명령 6] [01] 확인 (8.2.4)

```bash
kubectl get nodes
kubectl run hello-world --image=hello-world --restart=Never
kubectl get pod
kubectl delete pod hello-world
```

- 노드 3대 `Ready`, hello-world `Completed`면 쿠버네티스 세팅 끝.
- 마지막 줄은 9장 9.1에서 hello-world 파드를 지우는 것부터 시작하므로 선택이다. 9장을 책 그대로 따라가려면 지우지 않고 둔다.

---
다음: [04-k8s-addons.md](04-k8s-addons.md)
