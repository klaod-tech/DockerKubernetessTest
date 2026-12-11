# 07. 볼륨으로 데이터 유지하기 (교재 4.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 터미널 1, 호스트에서 시작한다.

## 핵심 개념
- **볼륨**: 도커가 관리하는 저장 공간. 실제 위치는 호스트의 `/var/lib/docker/volumes/볼륨이름/_data`이다.
- 컨테이너의 폴더에 볼륨을 연결(마운트)하면, 컨테이너를 지워도 데이터는 볼륨에 남는다. 새 컨테이너에 같은 볼륨을 연결하면 데이터를 다시 쓸 수 있다.
- 볼륨을 붙이는 방법은 두 가지이고, 결과는 같다.

| 방법 | 형식 |
|---|---|
| `--mount` | `--mount type=volume,source=볼륨,target=컨테이너경로` (항목 이름을 적어 읽기 쉬움) |
| `-v` | `-v 볼륨:컨테이너경로` (짧음) |

- PostgreSQL 18 이미지는 데이터를 `/var/lib/postgresql/18/docker`에 저장한다. 그래서 그 위 폴더인 **`/var/lib/postgresql`** 에 볼륨을 붙인다(17 이하는 `/var/lib/postgresql/data`였다).

---

## [명령 1] [server1] 볼륨 만들기

```bash
docker volume ls
docker volume create myvolume01
docker volume ls
```

**▼ 출력값 (마지막 ls)**
```
DRIVER    VOLUME NAME
local     myvolume01
```
- 앞 실습에서 생긴 이름 없는 볼륨(긴 영숫자 이름)이 더 보일 수 있다.

## [명령 2] [server1] 볼륨을 붙여 postgres 실행 (`--mount`)

```bash
docker container run -e POSTGRES_PASSWORD=mysecretpassword --mount type=volume,source=myvolume01,target=/var/lib/postgresql -d postgres
docker container ls
```

- `source=myvolume01`: 붙일 볼륨. `target=/var/lib/postgresql`: 컨테이너 안에서 볼륨이 보일 위치.

## [명령 3] [server1] 사용자 만들기

```bash
docker container exec -it {postgres 컨테이너 ID} /bin/bash
psql -U postgres
CREATE USER user01 PASSWORD '1234' SUPERUSER;
\du
\q
```

- `\du`: 사용자 목록을 본다. `user01`이 있어야 한다.

## [명령 4] [server1] 데이터 폴더 보기 (컨테이너 안)

```bash
cd /var/lib/postgresql/18/docker/
ls
exit
```

- PostgreSQL 18의 데이터 폴더로 이동한다. 이 폴더는 볼륨(`/var/lib/postgresql`) 안에 있다.
- `ls`에 `base`, `global`, `pg_wal`, `postgresql.conf` 등 DB 파일이 보인다.

## [명령 5] [server1] 컨테이너 지우기 (호스트)

```bash
docker container ls
docker container stop {postgres 컨테이너 ID}
docker container rm {postgres 컨테이너 ID}
```

## [명령 6] [server1] 같은 볼륨으로 새 컨테이너 (`-v`)

```bash
docker container run -e POSTGRES_PASSWORD=mysecretpassword -v myvolume01:/var/lib/postgresql -d postgres
docker container ls
```

- [명령 2]와 같은 연결을 `-v`로 짧게 썼다.

## [명령 7] [server1] 사용자가 남았는지 확인

```bash
docker exec -it {새 postgres 컨테이너 ID} /bin/bash
psql -U postgres
\du
\q
exit
```

**▼ 출력값 (\du, 일부)**
```
 Role name |                         Attributes
-----------+------------------------------------------------------------
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS
 user01    | Superuser
```
- 컨테이너를 지웠는데도 `user01`이 있다. 데이터가 볼륨에 남았기 때문이다.

## [명령 8] [server1] 볼륨 정보 보기 (호스트)

```bash
docker volume inspect myvolume01
```

**▼ 출력값**
```
[
    {
        "CreatedAt": "2023-11-02T05:15:10Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/myvolume01/_data",
        "Name": "myvolume01",
        "Options": null,
        "Scope": "local"
    }
]
```
- `Mountpoint`: 볼륨이 호스트에 실제로 저장된 위치이다. `CreatedAt`은 만든 시간이라 내 값은 다르다.

## [명령 9] [server1] 호스트에서 볼륨 안 보기

```bash
sudo -i
cd /var/lib/docker/volumes/myvolume01/_data/
ls
exit
```

- `sudo -i`: root로 바꾼다. 비밀번호 `1234`를 묻는다. `/var/lib/docker`는 root만 들어갈 수 있다.
- `ls`에서 PostgreSQL 데이터(18 이미지는 `18` 폴더)가 보인다.
- `exit`: root에서 `eevee`로 돌아온다.

## [명령 10] [server1] 정리

```bash
docker container ls
docker container stop {postgres 컨테이너 ID}
```

---
다음: [08-bind-mount.md](08-bind-mount.md)
