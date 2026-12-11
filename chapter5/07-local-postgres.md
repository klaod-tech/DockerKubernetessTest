# 07. Nginx, django와 로컬 PostgreSQL 연동 (교재 5.6)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch05/ex08`

## 핵심 개념
- 이번에는 PostgreSQL을 컨테이너가 아니라 **가상머신에 직접 설치**한다. Nginx와 django만 컨테이너이다.
- 컨테이너에서 가상머신(호스트)으로 가려면 **docker0의 IP(`172.17.0.1`)** 를 쓴다. 그래서 `settings.py`의 `HOST`가 `172.17.0.1`이 된다.
- PostgreSQL은 기본적으로 자기 자신(localhost)의 접속만 받는다. 컨테이너에서 접속하려면 **두 설정 파일**을 고쳐 바깥 접속을 허용한다.

| 파일 | 바꾸는 것 |
|---|---|
| `pg_hba.conf` | 어떤 주소에서 오는 접속을 허용할지 (`0.0.0.0/0` 추가) |
| `postgresql.conf` | 어떤 네트워크 장치에서 접속을 기다릴지 (`listen_addresses = '*'`) |

---

## [명령 1] [server1] PostgreSQL 저장소 등록과 설치 (호스트)

```bash
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get -y install postgresql
```

- 1줄: PostgreSQL 공식 저장소 주소를 apt 목록에 넣는다.
- 2줄: 저장소 서명 키를 등록한다. `apt-key is deprecated` 경고가 나와도 `OK`면 된다.
- 4줄: 설치한다. `-y`: 묻지 않고 바로 설치.

## [명령 2] [server1] 실행 확인

```bash
sudo systemctl status postgresql.service
```

- `active (exited)`이면 정상이다(실제 서버는 버전별 하위 서비스로 돌아간다). `q`로 나온다.

## [명령 3] [server1] postgres 비밀번호 정하기

```bash
sudo -i -u postgres
psql
```

```sql
\list
\password
\q
```

```bash
exit
```

- `sudo -i -u postgres`: 리눅스 사용자 `postgres`로 바꾼다. `psql`은 이 사용자로 비밀번호 없이 들어간다.
- `\list`: DB 목록. `\password`: 지금 사용자(postgres)의 비밀번호를 정한다 → **`mysecretpassword`를 두 번** 입력.
- `\q`로 psql 종료 → `exit`로 `eevee`로 돌아온다.

## [명령 4] [server1] 설치된 버전 확인

```bash
ls /etc/postgresql/
```

- 숫자 폴더 하나가 보인다(예: `18`). 이 숫자가 설치된 PostgreSQL 버전이다. 아래 `{버전}`에 넣는다.

## [파일] [server1] /etc/postgresql/{버전}/main/pg_hba.conf (한 줄 추가)

```bash
cd /etc/postgresql/{버전}/main  # ★ 변경 (책: cd /etc/postgresql/16/main)
ls
sudo vim pg_hba.conf
```

```text
host    all             all             0.0.0.0/0               scram-sha-256
```

- `# IPv4 local connections:` 아래 `127.0.0.1/32` 줄 **바로 밑**에 위 줄을 추가한다.
- 뜻: 모든 DB, 모든 사용자, **모든 IPv4 주소**에서 비밀번호(scram-sha-256)로 접속을 허용.
- 책은 PostgreSQL 16 기준이라 경로가 `/etc/postgresql/16/main`이다. 지금 설치하면 최신 버전이 깔려 숫자가 다르다.

## [파일] [server1] /etc/postgresql/{버전}/main/postgresql.conf (한 줄 수정)

```bash
sudo vim postgresql.conf
```

```text
listen_addresses = '*'
```

- `/listen_addresses`로 찾는다. 원래 `#listen_addresses = 'localhost'`로 **주석(#)** 처리되어 있다. `#`을 지우고 값을 `'*'`로 바꾼다.

## [명령 5] [server1] 재시작

```bash
sudo systemctl restart postgresql
sudo systemctl status postgresql.service
```

## [명령 6] [server1] ex08 만들기 (ex07 복사, PostgreSQL 폴더는 삭제)

```bash
cd ~/work/ch05/
ls
cp -r ex07 ex08
ls
cd ex08
ls
rm -r myPostgres03
mv myDjango03 myDjango04
mv myNginx03 myNginx04
ls
```

## [명령 7] [server1] docker0 IP 확인

```bash
ifconfig
```

- `docker0`의 `inet` 값(보통 `172.17.0.1`)을 확인한다. 이 값을 `HOST`에 쓴다.

## [파일] [server1] \~/work/ch05/ex08/myDjango04/myapp/myapp/settings.py (DATABASES 부분)

```bash
cd myDjango04/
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
        'HOST': '172.17.0.1',
        'PORT': '',
    }
}
```

- 06과 달라진 곳: `HOST`가 docker0 IP, `PORT`가 빈 값(기본 5432).
- `PASSWORD`는 [명령 3]에서 정한 비밀번호와 같아야 한다.

## [명령 8] [server1] 나머지 파일 확인하고 django 이미지 빌드

```bash
cd ../..
cat requirements.txt
cat Dockerfile
ls
docker image build . -t myweb04
```

- `requirements.txt`, `Dockerfile`은 06과 같아 고치지 않는다.

## [명령 9] [server1] Nginx 이미지 빌드

```bash
cd ~/work/ch05/ex08/
ls
cd myNginx04/
ls
cat default.conf
cat Dockerfile
docker image build . -t mynginx04
```

## [명령 10] [server1] 네트워크 만들고 실행

```bash
docker network create mynetwork04
docker network ls
docker container run -d --name djangotest --network mynetwork04 myweb04
docker container run -d --name nginxtest --network mynetwork04 -p 80:80 mynginx04
docker container ls
```

- 앞에서 쓴 `djangotest`·`nginxtest`가 남아 있으면 먼저 지운다([troubleshooting.md](troubleshooting.md)).
- 브라우저 `127.0.0.1:80` → django 로켓 화면.

## [명령 11] [server1] 연결 확인

```bash
docker container exec -it {djangotest ID} /bin/bash
ls
python manage.py inspectdb
exit
```

- 오류 없이 결과가 나오면 컨테이너의 django가 가상머신의 PostgreSQL에 연결된 것이다.

## [명령 12] [server1] 정리

```bash
docker container stop {nginxtest ID} {djangotest ID}
```

---
다음: [08-compose.md](08-compose.md)
