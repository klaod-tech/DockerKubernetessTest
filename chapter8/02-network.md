# 02. 고정 IP, hosts 파일, 방화벽 (교재 8.1.3\~8.1.5)

> ✅ **이 PC는 실습 환경이 이미 구축되어 있다** (`../setting/` 참고). 아래 설치 명령을 다시 실행하면 버전이 바뀌거나 충돌할 수 있어서 **설치 명령은 지웠다.** 확인만 한다.
> 원래 설치 과정 기록: `../setting/02-k8s-node.md`

## [명령 1] [server1·server2·server3] IP 확인

```bash
ip -br a | grep enp0s3
```

- `10.0.2.4` / `10.0.2.5` / `10.0.2.6`이면 된다.

## [명령 2] [server1] 이름으로 통신 확인

```bash
ping -c 2 myserver02; ping -c 2 myserver03
```

- 응답이 오면 된다.

---
다음: [03-kernel-containerd-swap.md](03-kernel-containerd-swap.md)
