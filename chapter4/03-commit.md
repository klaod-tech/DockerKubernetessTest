# 03. 컨테이너를 새 이미지로 저장하기 (교재 4.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 터미널 1·2를 번갈아 쓴다.

## 핵심 개념
- 컨테이너 안에서 설치한 프로그램은 **그 컨테이너에만** 있다. 컨테이너를 지우면 같이 사라지고, 같은 이미지로 새로 만든 컨테이너에는 없다.
- `docker container commit`: 지금 컨테이너 상태를 **새 이미지**로 저장한다. 그 이미지로 만든 컨테이너는 처음부터 프로그램이 들어 있다.

---

## [명령 1] [server1] ubuntu 컨테이너 들어가기 (터미널 1)

```bash
docker container run -it ubuntu
```

## [명령 2] [server1] ifconfig 해 보기 (터미널 1, 컨테이너 안)

```bash
ifconfig
```

**▼ 출력값**
```
bash: ifconfig: command not found
```
- ubuntu 이미지는 최소 구성이라 `ifconfig`가 없다. 일부러 확인하는 단계이다.

## [명령 3] [server1] net-tools 설치 (터미널 1, 컨테이너 안)

```bash
apt update && apt install net-tools
```

- 컨테이너 안에서는 이미 `root`라서 `sudo`가 필요 없다(이미지에 `sudo`도 없다).
- `[Y/n]`이 나오면 `y`.

## [명령 4] [server1] 컨테이너 IP 확인 (터미널 1, 컨테이너 안)

```bash
ifconfig
```

**▼ 출력값 (일부)**
```
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.17.0.2  netmask 255.255.0.0  broadcast 172.17.255.255
```
- 컨테이너 IP는 보통 `172.17.0.2`이다. 다른 컨테이너가 이미 실행 중이면 `172.17.0.3`처럼 다음 번호를 받는다.

## [명령 5] [server1] 컨테이너 ID 확인 (터미널 2)

```bash
docker container ls
```

- 터미널 1의 ubuntu 컨테이너 ID를 확인한다(예: `67f64db65b10`).

## [명령 6] [server1] 새 이미지로 저장 (터미널 2)

```bash
docker container commit {ubuntu 컨테이너 ID} my-ubuntu:0.1
```

- `my-ubuntu:0.1`: 새 이미지 이름은 `my-ubuntu`, 태그는 `0.1`로 저장한다.
- 출력으로 새 이미지 ID(`sha256:...`)가 한 줄 나온다.

## [명령 7] [server1] 원래 컨테이너 정리 (터미널 1)

```bash
exit
docker container ls -a
docker container rm {ubuntu 컨테이너 ID}
docker image ls
```

- `exit`: 컨테이너에서 나온다(컨테이너가 멈춘다).
- `rm`: net-tools를 설치했던 원래 컨테이너를 지운다.
- `docker image ls`: 목록에 `my-ubuntu   0.1`이 있어야 한다.

## [명령 8] [server1] 새 이미지로 컨테이너 실행 (터미널 1)

```bash
docker container run -it my-ubuntu:0.1
```

## [명령 9] [server1] ifconfig 확인 (터미널 1, 컨테이너 안)

```bash
ifconfig
exit
```

- 설치하지 않았는데도 `ifconfig`가 된다. 이미지에 net-tools가 들어 있기 때문이다.

## [명령 10] [server1] 그 컨테이너 다시 켜서 들어가기 (터미널 1)

```bash
docker container ls -a
docker container start {my-ubuntu:0.1 컨테이너 ID}
docker container attach {my-ubuntu:0.1 컨테이너 ID}
ifconfig
```

- `ls -a`에서 IMAGE가 `my-ubuntu:0.1`인 컨테이너 ID를 찾는다(예: `eafefe31241c`).
- 마지막 `ifconfig`은 컨테이너 안에서 실행된다. `eth0`의 `172.17.0.2`를 본다.

## [명령 11] [server1] 호스트의 네트워크 보기 (터미널 2)

```bash
ifconfig
```

**▼ 출력값 (일부)**
```
docker0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.17.0.1  netmask 255.255.0.0  broadcast 172.17.255.255
enp0s3: ...
        inet 10.0.2.4  ...
lo: ...
veth1a2b3c4: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
```
- `docker0`(`172.17.0.1`): 도커가 만든 가상 공유기. 컨테이너들은 여기에 연결된다.
- `veth...`: 실행 중인 컨테이너 하나당 하나씩 생기는 연결선이다. 컨테이너가 멈추면 사라진다.

## [명령 12] [server1] 컨테이너에서 나오기 (터미널 1)

```bash
exit
```

---
다음: [04-network.md](04-network.md)
