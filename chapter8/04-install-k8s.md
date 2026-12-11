# 04. kubelet·kubeadm·kubectl 설치 (교재 8.2.1)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 이 문서의 명령은 **세 노드 모두**에서 실행한다.

## 핵심 개념
| 프로그램 | 하는 일 |
|---|---|
| kubeadm | 클러스터를 만들고(`init`) 노드를 붙인다(`join`) |
| kubelet | 각 노드에서 파드를 실행·관리하는 서비스 |
| kubectl | 사용자가 클러스터에 명령을 보내는 도구 |
- 세 프로그램의 버전을 맞추고, 자동 업데이트로 버전이 바뀌지 않게 고정(`hold`)한다.

---

## [명령 1] [모든 노드] 필요한 패키지 설치

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl
```

## [명령 2] [모든 노드] 쿠버네티스 저장소 등록

```bash
sudo mkdir -p /etc/apt/keyrings
sudo curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

- 첫 줄: 서명 키를 둘 폴더를 만든다.
- 둘째 줄: 쿠버네티스 저장소의 서명 키를 받아 저장한다.
- 셋째 줄: **v1.29** 저장소 주소를 apt 목록에 추가한다.

## [명령 3] [모든 노드] 설치와 버전 고정

```bash
sudo apt-get update
sudo apt-get install -y kubelet=1.29.15-1.1 kubeadm=1.29.15-1.1 kubectl=1.29.15-1.1  # ★ 변경 (책: kubelet=1.26.5-00 kubeadm=1.26.5-00 kubectl=1.26.5-00)
sudo apt-mark hold kubelet kubeadm kubectl
```

- `=버전`: 지정한 버전으로 설치한다. 새 저장소(pkgs.k8s.io)는 `1.29.15-1.1` 형식을 쓴다. 받을 수 있는 버전은 `apt-cache madison kubelet`으로 볼 수 있다.
- `apt-mark hold`: `apt upgrade`를 해도 세 프로그램이 업데이트되지 않게 묶어 둔다.

## [명령 4] [모든 노드] 설치 확인

```bash
kubelet --version
kubeadm version
kubectl version --output=yaml
```

- `kubectl version`은 클러스터가 아직 없어서 마지막에 `The connection to the server localhost:8080 was refused` 같은 문구가 나올 수 있다. `clientVersion`이 보이면 설치는 된 것이다.

**▼ 출력값**
```text
Kubernetes v1.29.15
kubeadm version: &version.Info{Major:"1", Minor:"29", GitVersion:"v1.29.15", ...}
clientVersion:
  gitVersion: v1.29.15
```

---
다음: [05-master-node.md](05-master-node.md)
