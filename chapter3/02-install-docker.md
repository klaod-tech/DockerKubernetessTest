# 02. 도커 설치 (교재 3.2)

> ✅ **이 PC는 실습 환경이 이미 구축되어 있다** (`../setting/` 참고). 아래 설치 명령을 다시 실행하면 버전이 바뀌거나 충돌할 수 있어서 **설치 명령은 지웠다.** 확인만 한다.
> 원래 설치 과정 기록: `../setting/01-docker.md`

## [명령 1] [server1] 도커 서비스 확인

```bash
systemctl status docker --no-pager | head -3
```

- `active (running)`이면 된다.

## [명령 2] [server1] 권한 확인

```bash
groups
```

- `docker`가 들어 있으면 `sudo` 없이 docker 명령을 쓸 수 있다.

---
다음: [03-hello-world.md](03-hello-world.md)
