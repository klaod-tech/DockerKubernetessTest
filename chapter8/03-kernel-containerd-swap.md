# 03. 커널 모듈, containerd, swap (교재 8.1.6\~8.1.8)

> ✅ **이 PC는 실습 환경이 이미 구축되어 있다** (`../setting/` 참고). 아래 설치 명령을 다시 실행하면 버전이 바뀌거나 충돌할 수 있어서 **설치 명령은 지웠다.** 확인만 한다.
> 원래 설치 과정 기록: `../setting/02-k8s-node.md`

## [명령 1] [server1·server2·server3] swap·containerd 확인

```bash
free -h | grep Swap; grep SystemdCgroup /etc/containerd/config.toml; systemctl is-active containerd
```

- Swap이 `0B`, `SystemdCgroup = true`, `active`이면 된다.

---
다음: [04-install-k8s.md](04-install-k8s.md)
