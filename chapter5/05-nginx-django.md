# 05. Nginx와 django 연동 (교재 5.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch05/ex04`, `work/ch05/ex05`

## 핵심 개념
- **Nginx**: 앞에서 요청을 받는 웹 서버. 80번 포트로 받은 요청을 뒤쪽 django로 넘긴다(리버스 프록시).
- **gunicorn**: django의 `runserver`(개발용) 대신 쓰는 실제 서비스용 서버. Nginx와 django 사이를 잇는다.
- 흐름: 브라우저 → `:80` **nginxtest** 컨테이너 → `djangotest:8000` **gunicorn + django** 컨테이너.
- 두 컨테이너가 **같은 사용자 정의 네트워크**(`mynetwork02`)에 있으면, 서로를 **컨테이너 이름**(`djangotest`)으로 찾을 수 있다.

---

## [명령 1] [server1] ex04 만들기 (Nginx만 먼저)

```bash
cd work/ch05/
ls
mkdir ex04
ls
cd ex04
```

## [파일] [server1] \~/work/ch05/ex04/Dockerfile

```bash
vim Dockerfile
```

```dockerfile
FROM nginx:1.25.3
CMD ["nginx", "-g", "daemon off;"]
```

- `CMD [...]`: 대괄호 형식은 각 낱말을 따로 넘겨서 특수 문자(`-`, `;`)가 섞여도 정확하다.
- `daemon off;`: Nginx를 앞(포그라운드)에서 돌린다. 뒤로 숨으면 컨테이너는 할 일이 끝난 줄 알고 꺼진다.

## [명령 2] [server1] 빌드하고 실행

```bash
docker image build . -t mynginx01
docker image ls
docker container run -p 80:80 -d mynginx01
docker container ls
```

- 브라우저 `127.0.0.1:80` → **Welcome to nginx!** 화면이 나오면 된다.

## [명령 3] [server1] Nginx 설정 파일 보기

```bash
docker container exec -it {mynginx01 컨테이너 ID} /bin/bash
cd /etc/nginx/conf.d/
ls
cat default.conf
exit
```

- `/etc/nginx/conf.d/default.conf`: Nginx가 어느 포트로 받고 어디로 보낼지 정하는 파일이다. 뒤에서 이 파일을 우리 것으로 바꾼다.

## [명령 4] [server1] 컨테이너 정리

```bash
docker container stop {mynginx01 컨테이너 ID} {myweb01 컨테이너 ID}
```

- 04의 django 컨테이너와 방금 Nginx 컨테이너를 함께 멈춘다. ID를 띄어 쓰면 여러 개를 한 번에 멈출 수 있다.

## [명령 5] [server1] ex05 만들기 (ex03 + ex04 복사)

```bash
cd ~/work/ch05/
ls
mkdir ex05
ls
cp -r ex03 ex04 ex05
ls
cd ex05/
ls
mv ex03 myDjango02
mv ex04 myNginx02
ls
```

- `cp -r ex03 ex04 ex05`: 마지막 인자(`ex05`) 안으로 앞의 두 폴더를 복사한다.
- `mv`로 이름을 바꿔 역할이 보이게 한다.

| 폴더 | 파일 |
|---|---|
| `ex05/myDjango02` | `Dockerfile`, `myapp/`, `requirements.txt` |
| `ex05/myNginx02` | `Dockerfile`, `default.conf` |

## [파일] [server1] \~/work/ch05/ex05/myDjango02/requirements.txt

```bash
cd myDjango02
ls
vim requirements.txt
```

```text
django==4.2.7
gunicorn==20.1.0
```

## [파일] [server1] \~/work/ch05/ex05/myDjango02/Dockerfile

```bash
vim Dockerfile
```

```dockerfile
FROM python:3.11.6

WORKDIR /usr/src/app

COPY . .

RUN python -m pip install --upgrade pip
RUN pip install -r requirements.txt

WORKDIR ./myapp
CMD gunicorn --bind 0.0.0.0:8000 myapp.wsgi:application

EXPOSE 8000
```

- 04와 달라진 곳은 `CMD` 한 줄이다. `myapp.wsgi:application`: django 프로젝트 `myapp`의 `wsgi.py` 안 `application`을 gunicorn으로 띄운다.

## [명령 6] [server1] django 이미지 빌드

```bash
docker image build . -t myweb02
docker image ls
```

## [파일] [server1] \~/work/ch05/ex05/myNginx02/default.conf

```bash
cd ~/work/ch05/ex05/
ls
cd myNginx02/
ls
vim default.conf
```

```nginx
upstream myweb{
    server djangotest:8000;
}

server{
    listen 80;
    server_name localhost;

    location /{
        proxy_pass http://myweb;
    }
}
```

- `upstream myweb`: 요청을 넘길 곳에 `myweb`이라는 이름을 붙인다. 실제 주소는 **djangotest 컨테이너의 8000번**.
- `listen 80`: 80번으로 받는다. `location /`: 모든 주소 요청을 `myweb`으로 넘긴다.

## [파일] [server1] \~/work/ch05/ex05/myNginx02/Dockerfile

```bash
vim Dockerfile
```

```dockerfile
FROM nginx:1.25.3
RUN rm /etc/nginx/conf.d/default.conf
COPY default.conf /etc/nginx/conf.d/
CMD ["nginx", "-g", "daemon off;"]
```

- 기본 `default.conf`를 지우고 우리 `default.conf`를 넣는다(가운데 두 줄 추가).

## [명령 7] [server1] Nginx 이미지 빌드

```bash
docker image build . -t mynginx02
docker image ls
```

## [명령 8] [server1] 네트워크 만들기

```bash
docker network ls
docker network create mynetwork02
docker network ls
```

- 목록에 `mynetwork02 (bridge)`가 생긴다.

## [명령 9] [server1] 컨테이너 2개 실행 (django 먼저)

```bash
docker container run -d --name djangotest --network mynetwork02 myweb02
docker container run -d --name nginxtest --network mynetwork02 -p 80:80 mynginx02
docker container ls
```

- `--name djangotest`: 이 이름이 `default.conf`의 `server djangotest:8000`과 **같아야** 한다.
- django 컨테이너는 `-p`가 없다. 바깥에서는 Nginx(80)로만 들어온다.

## [단계 1] [윈도우] 브라우저 확인
- `127.0.0.1:80` → django 로켓 화면이 나오면 Nginx를 거쳐 django까지 연결된 것이다.

## [명령 10] [server1] 정리

```bash
docker container stop {nginxtest ID} {djangotest ID}
```

---
다음: [06-postgres-container.md](06-postgres-container.md)
