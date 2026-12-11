# 01. 쿠버네티스 기본 명령어 (교재 9.1)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch09/ex01`

## 핵심 개념
- `kubectl get ...`: 오브젝트 목록 보기, `kubectl delete ...`: 지우기, `kubectl apply -f 파일`: YAML 내용대로 만들기.
- `--restart=Never`는 끝나면 그대로 두고, `--restart=Always`는 끝나도 계속 다시 띄운다. 금방 끝나는 hello-world를 `Always`로 띄우면 재시작이 반복되어 `CrashLoopBackOff`가 된다.

---

## [명령 1] [server1] 클러스터 정보

```bash
kubectl cluster-info
kubectl get nodes
```

**▼ 출력값**
```text
Kubernetes control plane is running at https://10.0.2.4:6443
CoreDNS is running at https://10.0.2.4:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

## [명령 2] [server1] 파드 보기와 지우기

```bash
kubectl get pod
kubectl get pod -o wide
kubectl delete pod hello-world
kubectl get pod
```

- `-o wide`: 파드 IP, 어느 노드에서 도는지까지 보여 준다.
- 8장에서 만든 hello-world 파드를 지운다.

**▼ 출력값**
```text
NAME          READY   STATUS      RESTARTS   AGE   IP              NODE
hello-world   0/1     Completed   0          1h    192.168.131.1   myserver02
pod "hello-world" deleted
No resources found in default namespace.
```

## [명령 3] [server1] 재시작 정책 Always로 실행

```bash
kubectl run hello-world --image=hello-world --restart=Always
kubectl get pod
kubectl get all
```

- 잠시 뒤 다시 `kubectl get pod`을 하면 `RESTARTS` 숫자가 올라가고 `CrashLoopBackOff`가 보인다.
- `kubectl get all`: 파드·서비스·디플로이먼트 등 주요 오브젝트를 한 번에 본다.

**▼ 출력값**
```text
NAME          READY   STATUS             RESTARTS      AGE
hello-world   0/1     CrashLoopBackOff   3 (30s ago)   1m
```

## [명령 4] [server1] 지우기(안 지워질 때 강제)

```bash
kubectl delete pod hello-world
kubectl delete pod hello-world --grace-period=0 --force
```

- 첫 줄이 오래 멈춰 있으면 `Ctrl + C` 후 둘째 줄로 바로 지운다.
- `--grace-period=0 --force`: 종료 대기 시간 없이 즉시 지운다.

---

## [명령 5] [server1] ex01 폴더 만들기

```bash
cd ~/work
mkdir ch09
cd ch09
mkdir ex01
cd ex01
```

## [파일] [server1] \~/work/ch09/ex01/nginx-test01.yml

```bash
vim nginx-test01.yml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx01
spec:
  containers:
  - name: nginx-test01
    image: nginx:latest
```

- `kind: Pod`: 파드 한 개를 만든다.
- `metadata.name: nginx01`: 파드 이름.
- `containers`: 파드 안에 넣을 컨테이너 목록. 여기서는 nginx 컨테이너 한 개.

## [명령 6] [server1] YAML로 파드 만들기와 지우기

```bash
kubectl apply -f nginx-test01.yml
kubectl get pod
kubectl delete -f nginx-test01.yml
kubectl get pod
```

**▼ 출력값**
```text
pod/nginx01 created
NAME      READY   STATUS    RESTARTS   AGE
nginx01   1/1     Running   0          10s
pod "nginx01" deleted
```

---
다음: [02-deployment.md](02-deployment.md)
