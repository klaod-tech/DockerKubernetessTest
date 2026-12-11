# 04. kubelet·kubeadm·kubectl 설치 (교재 8.2.1)

> ✅ **이 PC는 실습 환경이 이미 구축되어 있다** (`../setting/` 참고). 아래 설치 명령을 다시 실행하면 버전이 바뀌거나 충돌할 수 있어서 **설치 명령은 지웠다.** 확인만 한다.
> 원래 설치 과정 기록: `../setting/03-k8s-cluster.md`

## [명령 1] [server1·server2·server3] 버전 확인

```bash
kubeadm version -o short; kubelet --version; apt-mark showhold
```

- `v1.29.15`, 그리고 hold 목록에 kubeadm·kubectl·kubelet이 있으면 된다.

---
다음: [05-master-node.md](05-master-node.md)
