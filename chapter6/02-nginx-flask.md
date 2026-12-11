# 02. Nginx와 Flask 연동 (교재 6.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch06/ex02/myFlask02`, `work/ch06/ex02/myNginx02f`

## 핵심 개념
- 흐름: 브라우저 `127.0.0.1:81` → **nginxtest**(81) → `flasktest:8001` **gunicorn + Flask**.
- 5장 05와 같은 구조이고 포트·이름만 다르다.

---

## [명령 1] [server1] ex02 만들기 (ex01 복사)

```bash
cd work/ch06
ls
mkdir ex02
ls
cp -r ex01 ex02
cd ex02
ls
mv ex01 myFlask02
ls
```

## [파일] [server1] \~/work/ch06/ex02/myFlask02/requirements.txt

```bash
cd myFlask02/
ls
vim requirements.txt
```

```text
flask==3.0.0
gunicorn==20.1.0
```

## [파일] [server1] \~/work/ch06/ex02/myFlask02/Dockerfile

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

CMD gunicorn --bind 0.0.0.0:8001 main:app

EXPOSE 8001
```

- `main:app`: `main.py` 파일 안의 `app` 객체를 gunicorn으로 띄운다.
- gunicorn이 띄우므로 `main.py`의 `if __name__ == '__main__':` 부분은 실행되지 않는다. 포트는 `--bind`의 8001이 쓰인다.

## [명령 2] [server1] Flask 이미지 빌드

```bash
ls
docker image build . -t myflask02
docker image ls
```

## [명령 3] [server1] Nginx 폴더 만들기

```bash
cd ~/work/ch06/ex02/
ls
mkdir myNginx02f
ls
cd myNginx02f
```

- 이름 끝 `f`는 Flask용 Nginx라는 표시이다.

## [파일] [server1] \~/work/ch06/ex02/myNginx02f/default.conf

```bash
vim default.conf
```

```nginx
upstream myweb{
    server flasktest:8001;
}

server{
    listen 81;
    server_name localhost;

    location /{
        proxy_pass http://myweb;
    }
}
```

- 5장과 다른 곳: 넘길 곳이 `flasktest:8001`, 받는 포트가 `81`.

## [파일] [server1] \~/work/ch06/ex02/myNginx02f/Dockerfile

```bash
vim Dockerfile
```

```dockerfile
FROM nginx:1.25.3
RUN rm /etc/nginx/conf.d/default.conf
COPY default.conf /etc/nginx/conf.d/
CMD ["nginx", "-g", "daemon off;"]
```

## [명령 4] [server1] Nginx 이미지 빌드

```bash
ls
docker image build . -t mynginx02f
docker image ls
```

## [명령 5] [server1] 네트워크 만들고 실행 (Flask 먼저)

```bash
docker network create mynetwork02f
docker network ls
docker container run -d --name flasktest --network mynetwork02f myflask02
docker container ls
docker container run -d --name nginxtest --network mynetwork02f -p 81:81 mynginx02f
docker container ls
```

- 5장의 `nginxtest`가 남아 있으면 이름이 겹친다([troubleshooting.md](troubleshooting.md)).

## [단계 1] [윈도우] 브라우저 확인
- `127.0.0.1:81` → `hello world!`. 80이 아니라 **81**이다.

## [명령 6] [server1] 정리

```bash
docker container stop {nginxtest ID} {flasktest ID}
```

---
다음: [03-compose.md](03-compose.md)
