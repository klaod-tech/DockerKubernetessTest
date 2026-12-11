# 4장 오류와 해결 모음

문서별로 정리했다. 각 문서 맨 위의 "막히면" 링크로 들어온다.

## 공통

| 상황 | 설명 |
|---|---|
| `permission denied while trying to connect to the Docker daemon socket` | docker 그룹 권한이 아직 적용되지 않았다. 3장 02 [명령 6]처럼 `exit` 후 다시 접속한다. |
| `Error response from daemon: No such container: ...` | ID를 잘못 넣었다. `docker container ls -a`로 다시 확인한다. |
| `toomanyrequests: You have reached your pull rate limit` | 도커 허브의 익명 다운로드 횟수 제한이다. 시간이 지난 뒤 다시 하거나 `docker login` 후 받는다. |

## 01-image-pull.md

| 상황 | 설명 |
|---|---|
| 도커 허브 사이트와 가상머신을 어떻게 연결하나 | 연결할 필요가 없다. 사이트는 이미지·태그를 눈으로 찾아보는 용도이고, `docker image pull`이 처음부터 도커 허브에서 받도록 되어 있다. |

## 02-container-basic.md

| 상황 | 설명 |
|---|---|
| Duplicate Session 창에서 로그인을 어디서 하나 | 새로 열린 창에 `login as:`가 나온다. 거기에 `eevee`, `1234`를 넣는다. 저장 세션에 사용자 이름을 넣어 두었다면 비밀번호만 묻는다. |
| `docker image rm` 시 `conflict: unable to remove repository reference "hello-world" (must force) - container ... is using its referenced image` | hello-world로 만든 컨테이너가 멈춘 채 남아 있다. `docker container ls -a`에서 IMAGE가 `hello-world`인 컨테이너를 모두 `docker container rm`으로 지운 뒤 다시 한다. |
| `You cannot remove a running container` | 실행 중인 컨테이너는 지울 수 없다. `stop` 후 `rm`. |
| `attach` 후 아무것도 안 보임 | 프롬프트가 안 그려진 것이다. Enter를 한 번 누른다. |

## 03-commit.md

| 상황 | 설명 |
|---|---|
| 컨테이너 IP가 `172.17.0.2`가 아님 | 다른 컨테이너가 실행 중이면 다음 번호(`.3`, `.4`)를 받는다. 실행 중인 컨테이너가 없을 때 처음 켠 것이 `.2`이다. 문제는 아니다. |
| `docker container ls`를 쳤는데 `command not found` | 터미널 1은 지금 컨테이너 안이다. 도커 명령은 호스트(터미널 2)에서 친다. |

## 05-copy-file.md

| 상황 | 설명 |
|---|---|
| `cd ch04 /` 후 위치가 이상함 | `cd`에 경로를 두 개(`ch04`, `/`) 준 형태이다. 오류가 나거나 다른 곳으로 이동할 수 있다. `cd ch04/`로 붙여 쓴다. |
| `docker container cp` 시 `lstat .../test01.txt: no such file or directory` | 터미널 2가 `~/work/ch04/ex01`에 있지 않다. 터미널 2에서 `cd ~/work/ch04/ex01/` 후 다시 한다. |

## 06-postgres.md

| 상황 | 설명 |
|---|---|
| `docer: command not found` | `docker` 철자 오타이다. |
| 컨테이너 bash에서 `\c test01 user01` 시 `bash: c: command not found` 비슷한 오류 | `\c`는 psql 명령이다. 먼저 `psql -U postgres`로 들어간 뒤 쓴다. |
| 두 번째 `run`에서 비밀번호 `mysevretpassword` | 첫 컨테이너와 철자가 다르다. 새 컨테이너라 실행은 되지만 비밀번호가 달라진다. `mysecretpassword`로 맞추는 것이 좋다. |
| `Conflict. The container name "/some-postgres" is already in use` | 같은 이름의 컨테이너가 남아 있다. 원래 것을 `rm`한 뒤 실행한다. |
| psql에서 엔터를 눌러도 실행 안 되고 `test01-#`로 바뀜 | `;`를 안 쳤다. `;`를 입력하고 Enter. |

## 07-volume.md

| 상황 | 설명 |
|---|---|
| `cd/var/lb/postgresql/data/` 시 `No such file or directory` | 세 군데가 문제다. `cd` 뒤 띄어쓰기, `lb`→`lib`, 그리고 PostgreSQL 18은 데이터가 `/var/lib/postgresql/18/docker`에 있다. |
| 볼륨을 `/var/lib/postgresql/data`에 붙였더니 컨테이너가 바로 멈춤 | PostgreSQL 18부터는 이 위치에 붙이면 오류를 내고 멈춘다(`docker logs ID`로 확인). `/var/lib/postgresql`에 붙인다. 책과 같은 경로를 쓰려면 `postgres:16` 등 17 이하 태그를 쓴다. |
| `docker container stop{ID}` 시 `command not found` | `stop`과 ID 사이에 띄어쓰기가 없다. |
| `cd /var/lib/docker/...` 시 `Permission denied` | root 전용 폴더이다. `sudo -i`로 root가 된 뒤 들어간다. |

## 08-bind-mount.md

| 상황 | 설명 |
|---|---|
| `invalid mount config for type "bine"` | `type=bind` 오타이다. |
| `invalid mount config ... bind source path does not exist` | `source` 경로가 없다. `pwd`로 확인한 절대 경로를 쓴다. |
| 호스트에서 `rm -rf test_dir` 시 `Permission denied` | 컨테이너에서 root로 만들어 주인이 root이다. 빈 폴더면 지워지지만, 안에 파일이 있으면 `sudo rm -rf test_dir`. |

## 09-tmpfs.md

| 상황 | 설명 |
|---|---|
| `docker\-d`로 이어 쓴 줄에서 오류 | `docker` 뒤에 띄어쓰기와 줄 끝 `\`가 필요하다. `destination=/var/lib/postgresql/18/docker \` 다음 줄에 `-d postgres`. |
| `docker inspect ... --format ''` 결과가 빈 줄 | `--format`에 아무 형식도 없어서 아무것도 안 찍힌다. 마운트를 보려면 `--format '{{ json .Mounts }}'`. |
| `Error: No such object: reverent_meitner` | 도커가 붙이는 이름은 매번 다르다. `docker container ls`의 NAMES 값을 쓴다. |
| 나중에 `postgres` 최신 버전이 19가 되면 경로가 다름 | `18`이 버전 번호이다. 이미지를 `postgres:18`로 고정하면 경로가 바뀌지 않는다. |
