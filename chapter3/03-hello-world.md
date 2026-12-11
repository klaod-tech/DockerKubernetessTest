# 03. hello world (교재 3.3)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 02에 이어서 진행한다.

## 핵심 개념
- `hello-world`는 도커가 제공하는 테스트용 이미지이다. 실행하면 안내 문구만 출력하고 바로 끝난다.
- 내 PC에 이미지가 없으면 **도커 허브에서 자동으로 내려받은 뒤(pull)** 컨테이너를 만들어 실행한다.

---

## [명령 1] [server1] 버전 확인

```bash
docker version
```

- 클라이언트(`docker` 명령)와 서버(도커 엔진) 버전을 함께 보여 준다. **Client와 Server가 둘 다 나와야** 정상이다.

**▼ 출력값 (일부)**
```
Client: Docker Engine - Community
 Version:           2x.x.x
...
Server: Docker Engine - Community
 Engine:
  Version:          2x.x.x
...
```
- 버전 숫자는 설치한 날짜에 따라 다르다.

## [명령 2] [server1] hello-world 실행

```bash
docker run hello-world
```

- `docker run 이미지`: 이미지로 컨테이너를 만들어 실행한다. 이미지가 없으면 먼저 내려받는다.

**▼ 출력값 (일부)**
```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
...
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```
- `Hello from Docker!`가 나오면 도커 설치가 끝난 것이다.

---
다음: [../chapter4/README.md](../chapter4/README.md)
