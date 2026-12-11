# 04. 가상머신에 우분투 설치하기 (교재 1.4)

> ✅ **이 PC는 실습 환경이 이미 구축되어 있다** (`../setting/` 참고). 아래 설치 명령을 다시 실행하면 버전이 바뀌거나 충돌할 수 있어서 **설치 명령은 지웠다.** 확인만 한다.
> 원래 설치 과정 기록: `../setting/README.md`

## [명령 1] [server1] ifconfig 있는지 확인 (없을 때만 설치)

```bash
which ifconfig || sudo apt install -y net-tools
```

- `/usr/sbin/ifconfig`가 나오면 이미 있다. 없으면 net-tools만 새로 설치한다(다른 프로그램 버전에 영향 없음).

---
다음: [05-network.md](05-network.md)
