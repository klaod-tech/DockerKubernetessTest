# 09. tmpfs 마운트 (교재 4.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 터미널 1, 호스트에서 진행한다.

## 핵심 개념
- **tmpfs 마운트**: 디스크가 아니라 **메모리**에 저장한다. 빠르지만 컨테이너가 멈추면 내용이 사라진다.
- 잠깐 쓰고 버릴 데이터나, 디스크에 남기면 안 되는 데이터에 쓴다.

| 방식 | 저장 위치 | 컨테이너를 지우면 |
|---|---|---|
| 볼륨 | `/var/lib/docker/volumes/...` | 남음 |
| 바인드 마운트 | 내가 정한 호스트 폴더 | 남음 |
| tmpfs | 메모리 | 사라짐 (멈춰도 사라짐) |

---

## [명령 1] [server1] tmpfs로 postgres 실행

```bash
docker container run \
-e POSTGRES_PASSWORD=mysecretpassword \
--mount type=tmpfs,destination=/var/lib/postgresql/18/docker \
-d postgres
docker container ls
```

- 줄 끝 `\`: 다음 줄에 이어서 한 명령으로 실행한다.
- `type=tmpfs,destination=경로`: 컨테이너의 그 경로를 메모리에 만든다. tmpfs는 호스트 쪽이 없어서 `source`를 쓰지 않는다.
- PostgreSQL 18의 데이터 폴더(`/var/lib/postgresql/18/docker`)를 메모리에 둔다.

## [명령 2] [server1] 마운트 정보 보기

```bash
docker inspect {내 컨테이너 이름} --format '{{ json .Mounts }}'
docker container ls
```

- `docker inspect 이름`: 컨테이너의 상세 정보를 본다. 이름은 [명령 1]의 `ls` 결과 NAMES 값(예: `reverent_meitner`)을 쓴다. ID를 넣어도 된다.
- `--format '{{ json .Mounts }}'`: 긴 정보 중 마운트 부분만 골라 보여 준다.

**▼ 출력값 (예시)**
```
[{"Type":"tmpfs","Source":"","Destination":"/var/lib/postgresql/18/docker","Mode":"","RW":true,"Propagation":""}]
```
- `Type`이 `tmpfs`이고 `Source`가 비어 있다. 호스트 쪽 저장 위치가 없다는 뜻이다.

## [명령 3] [server1] 정리

```bash
docker container stop {postgres 컨테이너 ID}
docker container rm {postgres 컨테이너 ID}
```

---
다음: [../chapter5/README.md](../chapter5/README.md)
