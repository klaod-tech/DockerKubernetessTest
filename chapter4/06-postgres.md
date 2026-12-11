# 06. PostgreSQL 컨테이너와 데이터 (교재 4.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 터미널 1, 호스트(`eevee@myserver01`)에서 시작한다.

## 핵심 개념
- 컨테이너를 **멈췄다 켜면** 안의 데이터가 남는다.
- 컨테이너를 **지우면** 안의 데이터도 같이 사라진다. 같은 이미지로 새로 만들어도 빈 상태이다.
- 그래서 데이터베이스처럼 남겨야 하는 데이터는 컨테이너 밖에 둔다(07 볼륨, 08 바인드 마운트).
- `postgres` 이미지는 2025년 9월부터 `latest`가 **PostgreSQL 18**이다. 18부터 데이터 폴더 위치가 바뀌었다(07에서 다룬다).

---

## [명령 1] [server1] postgres 이미지 받기

```bash
docker image pull postgres
docker image ls
```

## [명령 2] [server1] postgres 컨테이너 실행

```bash
docker container run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres
docker container ls
```

- `--name some-postgres`: 컨테이너 이름을 정한다. ID 대신 이 이름으로도 명령할 수 있다.
- `-e POSTGRES_PASSWORD=...`: 환경 변수를 넘긴다. postgres 이미지는 관리자 비밀번호가 **반드시** 있어야 실행된다.
- `-d`: 뒤에서(백그라운드) 실행하고 프롬프트를 바로 돌려준다. 출력으로 긴 컨테이너 ID가 나온다.

## [명령 3] [server1] 컨테이너 안에서 bash 열기

```bash
docker container exec -it {postgres 컨테이너 ID} /bin/bash
```

- `exec`: **이미 실행 중인** 컨테이너 안에서 명령을 하나 더 실행한다. 여기서는 `/bin/bash`를 열어 들어간다.
- `attach`와 달리 `exit`해도 컨테이너는 계속 돌아간다.

## [명령 4] [server1] psql 접속 (컨테이너 안)

```bash
psql -U postgres
```

- `psql`: PostgreSQL 명령 창. `-U postgres`: 관리자 계정으로 접속한다. 프롬프트가 `postgres=#`로 바뀐다.

## [명령 5] [server1] 사용자·DB 만들기 (psql)

```sql
CREATE USER user01 PASSWORD '1234' SUPERUSER;
CREATE DATABASE test01 OWNER user01;
\c test01 user01
```

- `CREATE USER`: 관리자 권한(`SUPERUSER`)을 가진 사용자 `user01`을 만든다.
- `CREATE DATABASE ... OWNER user01`: `test01` 데이터베이스를 만들고 주인을 `user01`로 정한다.
- `\c DB 사용자`: 그 DB에 그 사용자로 다시 접속한다. 프롬프트가 `test01=#`으로 바뀐다.

## [명령 6] [server1] 테이블 만들고 데이터 넣기 (psql)

```sql
CREATE TABLE table01(
id INTEGER PRIMARY KEY,
name VARCHAR(20));
\dt
SELECT * FROM table01;
INSERT INTO table01(id, name)
VALUES(1, 'Cheolwon'
);
SELECT * FROM table01;
```

- `CREATE TABLE`: `id`(정수, 겹치면 안 됨)와 `name`(글자 20자까지) 칸을 가진 표를 만든다.
- `\dt`: 테이블 목록을 본다.
- `INSERT INTO ... VALUES`: 한 줄을 넣는다.
- 마지막 `SELECT`로 넣은 줄을 확인한다(보내 주신 순서에는 없지만 확인용으로 넣었다).

**▼ 출력값 (마지막 SELECT)**
```
 id |   name
----+----------
  1 | Cheolwon
(1 row)
```

## [명령 7] [server1] 나오기

```bash
\q
exit
```

- `\q`: psql 종료. `exit`: 컨테이너 bash 종료(컨테이너는 계속 실행 중).

## [명령 8] [server1] 멈췄다 다시 켜기 (호스트)

```bash
docker container ls
docker container stop {postgres 컨테이너 ID}
docker container ls
docker container ls -a
docker container start {postgres 컨테이너 ID}
docker container ls
```

## [명령 9] [server1] 데이터가 남았는지 확인

```bash
docker container exec -it {postgres 컨테이너 ID} /bin/bash
psql -U postgres
\c test01 user01
\dt
SELECT * FROM table01;
\q
exit
```

- `\c`는 psql 명령이라 먼저 `psql -U postgres`로 들어간다.
- 멈췄다 켜도 `table01`과 `Cheolwon` 줄이 그대로 있다.

## [명령 10] [server1] 지우고 새로 만들기 (호스트)

```bash
docker container ls
docker container stop {postgres 컨테이너 ID}
docker container ls -a
docker container rm {postgres 컨테이너 ID}
docker container ls -a
docker container run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres
docker container ls
```

- 같은 이름(`some-postgres`)은 원래 컨테이너를 지운 뒤에만 다시 쓸 수 있다.

## [명령 11] [server1] 데이터가 사라졌는지 확인

```bash
docker container exec -it {새 postgres 컨테이너 ID} /bin/bash
psql -U postgres
\c test01 user01
\q
exit
```

**▼ 출력값 (\c)**
```
connection to server on socket "/var/run/postgresql/.s.PGSQL.5432" failed: FATAL:  database "test01" does not exist
```
- 컨테이너를 지웠으므로 `test01` DB가 없다. 접속에 실패하면 psql은 원래 접속(`postgres=#`)을 그대로 유지한다.

## [명령 12] [server1] 정리

```bash
docker container stop {새 postgres 컨테이너 ID}
docker container ls
```

---
다음: [07-volume.md](07-volume.md)
