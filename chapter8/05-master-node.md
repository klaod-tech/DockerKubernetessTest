# 05. 마스터 노드 설정 (교재 8.2.2)

> ✅ **이 PC는 실습 환경이 이미 구축되어 있다** (`../setting/` 참고). 아래 설치 명령을 다시 실행하면 버전이 바뀌거나 충돌할 수 있어서 **설치 명령은 지웠다.** 확인만 한다.
> 원래 설치 과정 기록: `../setting/03-k8s-cluster.md`

## [명령 1] [server1] 컨트롤 플레인·calico 확인

```bash
kubectl get pods -n calico-system
```

- calico 파드가 모두 `Running`이면 된다. `kubeadm init`은 다시 하지 않는다.

---
다음: [06-worker-node.md](06-worker-node.md)
