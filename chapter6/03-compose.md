# 03. 도커 컴포즈로 실행 (교재 6.3)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch06/ex03/docker-compose.yml`

## 핵심 개념
- 02에서 `network create`, `run` 두 번 한 것을 `docker-compose.yml` 하나로 한다. 항목 뜻은 5장 08과 같다.

---

## [명령 1] [server1] ex03 만들기 (ex02 복사)

```bash
cd work/ch06/
ls
cp -r ex02 ex03
ls
cd ex03
ls
mv myFlask02 myFlask03
mv myNginx02f myNginx03f
ls
```

## [파일] [server1] \~/work/ch06/ex03/docker-compose.yml

```bash
vim docker-compose.yml
```

```yaml
version: "3"

services:
  flasktest:
    build: ./myFlask03
    networks:
      - composenet03
    restart: always

  nginxtest:
    build: ./myNginx03f
    networks:
      - composenet03
    ports:
      - "81:81"
    depends_on:
      - flasktest
    restart: always

networks:
  composenet03:
```

- 서비스 이름 `flasktest`가 `default.conf`의 `server flasktest:8001`과 같아야 한다.

## [명령 2] [server1] 빌드하고 실행

```bash
ls
docker compose up -d --build
docker container ls
```

- `ex03-flasktest-1`, `ex03-nginxtest-1` 두 컨테이너가 `Up`이면 된다.
- 브라우저 `127.0.0.1:81` → `hello world!`.

## [명령 3] [server1] Nginx 접속 기록 보기

```bash
docker container logs {ex03-nginxtest-1 ID}
```

- `docker container logs`: 컨테이너가 화면에 찍은 내용을 본다. 브라우저로 들어간 기록(`"GET / HTTP/1.1" 200`)이 보인다.

## [명령 4] [server1] 내리기

```bash
docker compose down
```

---
다음: [../chapter7/README.md](../chapter7/README.md) (1부 도커 끝, 2부 쿠버네티스 시작)
