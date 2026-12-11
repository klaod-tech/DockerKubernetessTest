# 06. Nginx, django, PostgreSQL 컨테이너 연동 (교재 5.5)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch05/ex06`, `work/ch05/ex07`

## 핵심 개념
- 흐름: 브라우저 → `:80` **nginxtest** → `:8000` **djangotest**(gunicorn + django) → `:5432` **postgrestest**(PostgreSQL).
- django가 기본 DB(sqlite) 대신 PostgreSQL을 쓰도록 `settings.py`의 `DATABASES`를 바꾼다. `HOST`에는 **PostgreSQL 컨테이너 이름**을 쓴다.
- PostgreSQL 데이터는 볼륨(`myvolume03`)에 둔다(4장 07 볼륨과 같은 원리).
- 여기서는 `postgres:15.4` 이미지라 데이터 경로가 `/var/lib/postgresql/data`이다(4장의 18 버전과 다르다).

---

## [명령 1] [server1] ex06 만들기 (PostgreSQL)

```bash
cd work/ch05/
ls
mkdir ex06
cd ex06
```

## [파일] [server1] \~/work/ch05/ex06/Dockerfile

```bash
vim Dockerfile
```

```dockerfile
FROM postgres:15.4
```

## [명령 2] [server1] 빌드하고 볼륨 연결해 실행

```bash
docker image build . -t mypostgres03
docker image ls
docker volume create myvolume03
docker volume ls
docker container run -e POSTGRES_PASSWORD=mysecretpassword --mount type=volume,source=myvolume03,target=/var/lib/postgresql/data -d mypostgres03
docker container ls
docker container stop {mypostgres03 컨테이너 ID}
```

- 잘 켜지는지만 확인하고 멈춘다. 실제 연결은 [명령 7]에서 이름을 붙여 다시 실행한다.

## [명령 3] [server1] ex07 만들기 (ex05 + ex06 복사)

```bash
cd ~/work/ch05
ls
cp -r ex05 ex07
ls
cp -r ex06 ex07
cd ex07
ls
mv myDjango02 myDjango03
mv myNginx02 myNginx03
mv ex06 myPostgres03
ls
```

| 폴더 | 파일 |
|---|---|
| `ex07/myDjango03` | `Dockerfile`, `myapp/`, `requirements.txt` |
| `ex07/myNginx03` | `Dockerfile`, `default.conf` (05와 같음) |
| `ex07/myPostgres03` | `Dockerfile` (ex06과 같음) |

## [파일] [server1] \~/work/ch05/ex07/myDjango03/myapp/myapp/settings.py (DATABASES 부분)

```bash
cd myDjango03/
ls
cd myapp/myapp/
ls
vim settings.py
```

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': 'mysecretpassword',
        'HOST': 'postgrestest',
        'PORT': 5432,
    }
}
```

- 원래 `sqlite3`를 쓰던 `DATABASES` 덩어리를 통째로 위 내용으로 바꾼다.
- `PASSWORD`: 컨테이너 실행 때 넣을 `POSTGRES_PASSWORD`와 같아야 한다.
- `HOST`: PostgreSQL 컨테이너 이름(`--name postgrestest`).

## [파일] [server1] \~/work/ch05/ex07/myDjango03/requirements.txt

```bash
cd ../..
ls
vim requirements.txt
```

```text
django==4.2.7
gunicorn==20.1.0
psycopg2==2.9.9
```

- `psycopg2`: django가 PostgreSQL에 접속할 때 쓰는 라이브러리를 추가한다.
- `Dockerfile`은 05(myDjango02)와 같아서 고치지 않는다.

## [명령 4] [server1] django 이미지 빌드

```bash
docker image build . -t myweb03
docker image ls
```

## [명령 5] [server1] Nginx 이미지 빌드

```bash
cd ~/work/ch05/ex07/
ls
cd myNginx03/
docker image build . -t mynginx03
docker image ls
```

- `default.conf`, `Dockerfile` 모두 05와 같다. 이름만 `mynginx03`으로 새로 빌드한다.

## [명령 6] [server1] 네트워크 만들기

```bash
docker network create mynetwork03
docker network ls
```

## [명령 7] [server1] PostgreSQL 컨테이너 실행

```bash
docker container run --name postgrestest \
--network mynetwork03 \
-e POSTGRES_PASSWORD=mysecretpassword \
--mount type=volume,source=myvolume03,target=/var/lib/postgresql/data \
-d mypostgres03
docker container ls
```

- 다섯 줄을 한 번에 붙여 넣는다(줄 끝 `\`로 이어짐).

## [명령 8] [server1] django, Nginx 컨테이너 실행

```bash
docker container run -d --name djangotest --network mynetwork03 myweb03
docker container run -d --name nginxtest --network mynetwork03 -p 80:80 mynginx03
docker container ls
```

- 05에서 쓴 `djangotest`, `nginxtest` 컨테이너가 남아 있으면 이름이 겹쳐 실패한다([troubleshooting.md](troubleshooting.md)).
- 세 컨테이너가 모두 `Up`이면 된다. 브라우저 `127.0.0.1:80` → django 로켓 화면.

## [명령 9] [server1] django–PostgreSQL 연결 확인

```bash
docker container exec -it {djangotest ID} /bin/bash
ls
python manage.py inspectdb
python manage.py makemigrations
python manage.py migrate
exit
```

- `inspectdb`: 연결된 DB의 표를 읽어 django 코드로 보여 준다. 오류 없이 `from django.db import models` 등이 나오면 **DB 연결 성공**이다.
- `makemigrations`: 바뀐 모델이 없으면 `No changes detected`.
- `migrate`: PostgreSQL에 django 기본 표를 만든다. `OK`가 여러 줄 나온다.

## [명령 10] [server1] 정리

```bash
docker container stop {nginxtest ID} {djangotest ID} {postgrestest ID}
```

---
다음: [07-local-postgres.md](07-local-postgres.md)
