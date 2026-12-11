# 06. 워커 노드 연결과 테스트 (교재 8.2.3\~8.2.4)

> ✅ **이 PC는 실습 환경이 이미 구축되어 있다** (`../setting/` 참고). 아래 설치 명령을 다시 실행하면 버전이 바뀌거나 충돌할 수 있어서 **설치 명령은 지웠다.** 확인만 한다.
> 원래 설치 과정 기록: `../setting/03-k8s-cluster.md`

## [명령 1] [server1] 노드 확인

```bash
kubectl get nodes
```

- myserver01~03 세 대 모두 `Ready`이면 된다. `kubeadm join`은 다시 하지 않는다.

## [명령 2] [server1] hello-world 파드 실행 (8.2.4)

```bash
kubectl get pod hello-world || kubectl run hello-world --image=hello-world --restart=Never
kubectl get pod
```

- setting에서 이미 만들었으면 새로 만들지 않고 그대로 보여 준다. `Completed`가 나오면 된다. 9장 9.1이 이 파드를 지우는 것부터 시작한다.

---
다음: [07-remove.md](07-remove.md)
