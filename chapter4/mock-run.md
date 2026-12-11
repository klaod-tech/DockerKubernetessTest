# 4장 모의 실행 기록

> **실제 VM에서 돌린 결과가 아니다.** 1\~3장(또는 `setting`)까지 끝낸 학생이 이 장 문서를 그대로 따라 했다고 가정한 예상 화면과 막힐 만한 곳이다. IP·ID·시간·해시는 사람마다 다르다.

## 판정 요약
| 문서 | 판정 | 주의 |
|---|---|---|
| 01-image-pull | 통과 | 학교망 동시 다운로드 시 `toomanyrequests`(429) 가능 |
| 02-container-basic | 통과 | 터미널 2개를 쓰는 문서라 PuTTY 창을 하나 더 연다 |
| 03-commit | 통과 | |
| 04-network | 통과 | |
| 05-copy-file | 통과 | 컨테이너 ID 대신 이름을 써도 된다 |
| 06-postgres | 통과 | PostgreSQL 18 이미지라 데이터 경로가 `/var/lib/postgresql/18/docker` |
| 07-volume | 통과 | 위와 같은 경로 문제(문서는 18 기준으로 고쳐 둠) |
| 08-bind-mount | 통과 | `type=bind` 철자 |
| 09-tmpfs | 통과 | |

## 주요 화면
```text
eevee@myserver01:~$ docker image pull python:3.11.6
3.11.6: Pulling from library/python
Status: Downloaded newer image for python:3.11.6
eevee@myserver01:~$ docker container run -it ubuntu
root@3e1f2c9a7b4d:/# ifconfig
bash: ifconfig: command not found          ← 03에서 net-tools 설치 후 commit하는 이유
eevee@myserver01:~$ docker container commit 3e1f2c9a7b4d my-ubuntu:0.1
sha256:9b1c...
eevee@myserver01:~$ docker container run -e POSTGRES_PASSWORD=mysecretpassword -d postgres
eevee@myserver01:~$ docker container exec -it {ID} /bin/bash
root@a1b2c3d4e5f6:/# psql -U postgres
postgres=# \c test01 user01
You are now connected to database "test01" as user "user01".
root@a1b2c3d4e5f6:/# cd /var/lib/postgresql/18/docker/
eevee@myserver01:~$ docker inspect {내 컨테이너 이름} --format '{{ json .Mounts }}'
[{"Type":"tmpfs","Source":"","Destination":"/var/lib/postgresql/18/docker",...}]
```

## 주의할 곳
- 06·07: 지금 `postgres` 최신 이미지는 18이라 책(16)과 데이터 폴더가 다르다. 문서에는 18 경로로 반영되어 있다.
- 02 [명령 13]: hello-world 컨테이너를 지우지 않고 이미지를 지우면 `conflict: unable to remove repository reference`. 문서 순서대로 하면 안 난다.
- 모든 문서: 컨테이너 ID는 앞 4\~5글자만 써도 된다.
