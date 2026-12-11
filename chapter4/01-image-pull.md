# 01. 도커 허브와 이미지 내려받기 (교재 4.1\~4.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 터미널 1에서 진행한다.

## 핵심 개념
| 용어 | 뜻 |
|---|---|
| 이미지 | 컨테이너를 만드는 틀(설계도). 읽기 전용이다. |
| 컨테이너 | 이미지로 만들어 실행한 것. 하나의 이미지로 여러 컨테이너를 만들 수 있다. |
| 도커 허브 | 이미지를 모아 둔 공개 저장소. `docker image pull`은 따로 설정하지 않으면 여기서 받는다. |
| 태그 | 이미지의 버전 이름. `python:3.11.6`의 `3.11.6`. 안 쓰면 `latest`(최신)가 붙는다. |

---

## [단계 1] [윈도우] 도커 허브 둘러보기 (윈도우 브라우저)
- 윈도우 브라우저에서 `https://hub.docker.com` 접속 → 검색창에 `ubuntu` 검색 → **ubuntu (Docker Official Image)** 클릭.
- **Tags** 탭에서 받을 수 있는 버전(태그) 목록을 본다.
- 가상머신과 연결하는 작업이 아니다. **어떤 이미지·태그가 있는지 눈으로 확인만** 한다. 로그인도 필요 없다.
- 실제로 받는 일은 [명령 2]의 `docker image pull`이 한다. 도커가 처음부터 도커 허브를 기본 저장소로 쓰기 때문에 따로 연동할 필요가 없다.

## [명령 1] [server1] hello-world 실행

```bash
docker run hello-world
```

- 3장에서 해 봤다면 이미지가 이미 있어 바로 실행된다.
- 처음이면 `Unable to find image 'hello-world:latest' locally`가 나오고 자동으로 내려받는다. 이미지를 받은 적이 없으니 당연한 메시지이다.

## [명령 2] [server1] ubuntu 이미지 받기

```bash
docker image pull ubuntu
```

- `docker image pull 이미지`: 도커 허브에서 이미지를 내려받기만 한다(실행은 안 함).
- 태그를 안 썼으므로 `ubuntu:latest`를 받는다.

**▼ 출력값 (일부)**
```
Using default tag: latest
latest: Pulling from library/ubuntu
...
Status: Downloaded newer image for ubuntu:latest
docker.io/library/ubuntu:latest
```

## [명령 3] [server1] python 3.11.6 이미지 받기

```bash
docker image pull python:3.11.6
```

- `이미지:태그` 형식으로 버전을 정해서 받는다.

## [명령 4] [server1] 이미지 목록 확인

```bash
docker image ls
```

- 내 가상머신에 있는 이미지 목록을 본다. `python`, `ubuntu`, `hello-world`가 있어야 한다.

**▼ 출력값 (예시)**
```
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
ubuntu        latest    ...            ...            78MB
python        3.11.6    ...            ...            1.01GB
hello-world   latest    ...            ...            10kB
```
- ID·날짜·크기는 받은 시점에 따라 다르다.

---
다음: [02-container-basic.md](02-container-basic.md)
