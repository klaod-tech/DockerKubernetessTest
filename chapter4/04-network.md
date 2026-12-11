# 04. 도커 컨테이너 네트워크 (교재 4.3)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 03에서 만든 `my-ubuntu:0.1`(net-tools 설치됨) 이미지를 쓴다.

## 핵심 개념
| 네트워크 | 컨테이너가 받는 네트워크 |
|---|---|
| `bridge` (기본값) | `docker0`에 연결된 자기만의 IP(`172.17.0.x`) |
| `host` | 호스트(가상머신)의 네트워크를 **그대로 같이 씀**. IP가 호스트와 같다 |
| `none` | 네트워크 없음. `lo`(자기 자신)만 있다 |

---

## [명령 1] [server1] 네트워크 목록 (터미널 2)

```bash
docker network ls
```

**▼ 출력값 (예시)**
```
NETWORK ID     NAME      DRIVER    SCOPE
1a2b3c4d5e6f   bridge    bridge    local
2b3c4d5e6f7a   host      host      local
3c4d5e6f7a8b   none      null      local
```

## [명령 2] [server1] host 네트워크로 실행 (터미널 1)

```bash
docker container run -it --network=host my-ubuntu:0.1
ifconfig
exit
```

- `--network=host`: 호스트 네트워크를 같이 쓴다.
- `ifconfig` 결과가 터미널 2(호스트)의 `ifconfig`과 같다. `docker0`, `enp0s3`(`10.0.2.4`) 등이 그대로 보인다.
- 프롬프트의 이름도 컨테이너 ID 대신 `myserver01`로 보인다.

## [명령 3] [server1] none 네트워크로 실행 (터미널 1)

```bash
docker container run -it --network=none my-ubuntu:0.1
ifconfig
exit
```

- `--network=none`: 네트워크를 연결하지 않는다.

**▼ 출력값 (ifconfig)**
```
lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
```
- `eth0`가 없고 `lo`만 있다.

---
다음: [05-copy-file.md](05-copy-file.md)
