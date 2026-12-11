# 06. 워커 노드 연결과 테스트 (교재 8.2.3\~8.2.4)

> 막히면 [troubleshooting.md](troubleshooting.md)

## 핵심 개념
- 워커 노드는 05에서 복사해 둔 `kubeadm join` 명령으로 클러스터에 붙는다.
- 워커에서도 kubectl을 쓰도록 마스터의 `~/.kube/config`를 복사해 온다.

---

## [명령 1] [02] 접속 정보 복사

```bash
mkdir -p $HOME/.kube
scp -p eevee@10.0.2.4:~/.kube/config ~/.kube/config
```

- `scp`: 다른 서버(myserver01)의 파일을 ssh로 복사해 온다. 비밀번호를 물으면 eevee 비밀번호를 넣는다.

## [명령 2] [02] 클러스터에 참여

```bash
sudo -i
kubeadm join 10.0.2.4:6443 --token vfz6ym.26ddrc6codgj5fqx --discovery-token-ca-cert-hash sha256:c393cba1a38208be852a2059e93e0b57ff981c2f6f4eaac3b8d23502c2d4cc7e --cri-socket /run/containerd/containerd.sock
exit
```

> 이 PC 클러스터(2026-12-11 init)의 실제 값이다. **해시는 클러스터를 다시 `kubeadm init`하지 않는 한 그대로**지만, **토큰은 24시간 뒤(2026-12-12 오전 11시쯤) 만료**된다. 그 뒤에 노드를 다시 붙여야 하면 myserver01에서 `sudo kubeadm token create --print-join-command`로 새 토큰을 받는다.


- `{...}` 부분은 05 [명령 3] 출력에 나온 값을 그대로 쓴다. 끝에 `--cri-socket`만 덧붙인다.

**▼ 출력값**
```text
This node has joined the cluster:
* Certificate signing request was sent to apiserver and a response was received.
* The Kubelet was informed of the new secure connection details.
```

## [명령 3] [03] 같은 작업 반복
myserver03에서 [명령 1]\~[명령 2]를 그대로 실행한다.

## [명령 4] [01] 노드 확인

```bash
kubectl get nodes
```

- 새 노드는 calico가 올라올 때까지 1\~2분 `NotReady`일 수 있다.

**▼ 출력값**
```text
NAME         STATUS   ROLES           AGE   VERSION
myserver01   Ready    control-plane   30m   v1.29.15
myserver02   Ready    <none>          3m    v1.29.15
myserver03   Ready    <none>          2m    v1.29.15
```

---

## [명령 5] [01] hello-world 파드 실행 (8.2.4)

```bash
kubectl run hello-world --image=hello-world --restart=Never
kubectl get pod
```

- `kubectl run`: 이미지로 파드 하나를 바로 만든다.
- `--restart=Never`: 실행이 끝나도 다시 띄우지 않는다. hello-world는 글자만 출력하고 끝나는 이미지라서 `Completed`가 정상이다.

**▼ 출력값**
```text
NAME          READY   STATUS      RESTARTS   AGE
hello-world   0/1     Completed   0          15s
```

---
다음: [07-remove.md](07-remove.md)
