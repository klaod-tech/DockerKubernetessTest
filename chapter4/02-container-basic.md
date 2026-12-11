# 02. 컨테이너 실행·정지·삭제 (교재 4.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 터미널 1에서 시작한다. 중간에 터미널 2를 연다.

## 핵심 개념
| 명령 | 하는 일 |
|---|---|
| `docker container run 이미지` | 이미지로 컨테이너를 **새로 만들어** 실행한다 |
| `docker container ls` | **실행 중인** 컨테이너 목록 |
| `docker container ls -a` | 멈춘 것까지 **모든** 컨테이너 목록 |
| `docker container stop / start ID` | 멈추기 / 멈춘 컨테이너 다시 켜기 |
| `docker container attach ID` | 실행 중인 컨테이너 안으로 다시 들어가기 |
| `docker container rm ID` | 컨테이너 삭제 (멈춘 것만) |
| `docker image rm ID` | 이미지 삭제 |

- 컨테이너는 **안에서 돌릴 일이 끝나면 바로 멈춘다.** `ubuntu`는 기본 명령이 `bash`인데, 입력 창(터미널)을 안 붙여 주면 할 일이 없어 곧바로 끝난다.

---

## [명령 1] [server1] ubuntu 컨테이너 실행 (터미널 1)

```bash
docker container run ubuntu
```

- 아무것도 출력되지 않고 바로 프롬프트로 돌아온다. 실행되자마자 끝났기 때문이다.

## [명령 2] [server1] python 컨테이너 실행 (터미널 1)

```bash
docker container run python:3.11.6
```

- 이것도 바로 끝난다. 기본 명령인 `python3`가 입력 창이 없어서 곧바로 종료된다.

## [명령 3] [server1] 실행 중인 컨테이너 목록

```bash
docker container ls
```

**▼ 출력값**
```
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```
- 둘 다 이미 끝나서 목록이 비어 있다.

## [명령 4] [server1] 모든 컨테이너 목록

```bash
docker container ls -a
```

**▼ 출력값 (예시)**
```
CONTAINER ID   IMAGE           COMMAND       CREATED          STATUS                      PORTS     NAMES
a1b2c3d4e5f6   python:3.11.6   "python3"     10 seconds ago   Exited (0) 9 seconds ago              ...
b2c3d4e5f6a7   ubuntu          "/bin/bash"   20 seconds ago   Exited (0) 19 seconds ago             ...
c3d4e5f6a7b8   hello-world     "/hello"      5 minutes ago    Exited (0) 5 minutes ago              ...
```
- `Exited`: 멈춘 상태. `NAMES`는 이름을 안 정하면 도커가 아무렇게나(예: `reverent_meitner`) 붙인다.

## [명령 5] [server1] ubuntu 컨테이너 안으로 들어가기 (터미널 1)

```bash
docker container run -it ubuntu
```

- `-i`: 입력을 계속 받는다. `-t`: 터미널 화면을 붙여 준다. 둘을 합쳐 `-it`로 쓴다.
- 프롬프트가 `root@67f64db65b10:/#`처럼 바뀌면 컨테이너 안이다. @ 뒤가 **컨테이너 ID**이다.

## [명령 6] [server1] 컨테이너 안 둘러보기 (터미널 1, 컨테이너 안)

```bash
ls
```

**▼ 출력값**
```
bin  boot  dev  etc  home  lib  lib32  lib64  libx32  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
```
- 우분투 기본 폴더가 보인다. 컨테이너 안은 별도의 작은 리눅스이다.

## [단계 1] [server1] 터미널 2 열기
- 터미널 1(PuTTY 창)의 **제목 표시줄을 마우스 오른쪽 클릭** → **Duplicate Session**.
- 같은 서버로 새 PuTTY 창이 열린다. **새 창에서** `login as:` → `eevee`, `password:` → `1234`를 입력한다(1장 접속과 같다).
- 이제부터 새 창을 **터미널 2**라고 부른다. 터미널 2는 가상머신(호스트)에 있다.

## [명령 7] [server1] 실행 중인 컨테이너 확인 (터미널 2)

```bash
docker container ls
```

**▼ 출력값 (예시)**
```
CONTAINER ID   IMAGE     COMMAND       CREATED          STATUS          PORTS     NAMES
d76df85ca90e   ubuntu    "/bin/bash"   30 seconds ago   Up 29 seconds             ...
```
- 터미널 1에서 들어가 있는 ubuntu 컨테이너가 `Up`(실행 중)으로 보인다.

## [명령 8] [server1] 컨테이너 멈추기 (터미널 2)

```bash
docker container stop {컨테이너 ID}
```

- [명령 7]의 ID를 넣는다(예: `d76df85ca90e`).
- 10초쯤 걸린다. 끝나면 **터미널 1**이 컨테이너에서 쫓겨나 `eevee@myserver01:~$`로 돌아온다.

## [명령 9] [server1] 멈춘 컨테이너 다시 켜기 (터미널 1)

```bash
docker container start {컨테이너 ID}
docker container ls
```

- `start`: 멈춘 컨테이너를 다시 켠다. 새로 만드는 `run`과 다르다. 같은 ID가 다시 `Up`이 된다.

## [명령 10] [server1] 다시 들어가기 (터미널 1)

```bash
docker container attach {컨테이너 ID}
```

- 실행 중인 컨테이너의 입력 창에 다시 연결한다. 프롬프트가 안 보이면 Enter를 한 번 누른다.

## [명령 11] [server1] 나오기 (터미널 1, 컨테이너 안)

```bash
exit
```

- `exit`로 나오면 컨테이너의 `bash`가 끝나므로 **컨테이너도 멈춘다.**

## [명령 12] [server1] 컨테이너 삭제 (터미널 1)

```bash
docker container ls -a
docker container rm {컨테이너 ID}
docker container ls -a
```

- `rm`: 멈춘 컨테이너를 지운다. 두 번째 `ls -a`에서 그 ID가 없어져야 한다.

## [명령 13] [server1] hello-world 컨테이너 정리 (터미널 1)

```bash
docker container ls -a
docker container rm {hello-world 컨테이너 ID}
```

- 이미지를 지우려면 그 이미지로 만든 컨테이너가 **하나도 없어야** 한다. `ls -a`에서 IMAGE가 `hello-world`인 컨테이너를 모두 지운다(3장과 01에서 실행한 것).
- 여러 개면 ID를 띄어 써서 한 번에 지운다: `docker container rm ID1 ID2`.

## [명령 14] [server1] 이미지 삭제 (터미널 1)

```bash
docker image ls
docker image rm {hello-world 이미지 ID}
docker image ls
```

- 첫 줄의 목록에서 `hello-world`의 IMAGE ID를 넣는다(예: `9c7a54a9a43c`).
- 마지막 `ls`에서 `hello-world`가 없어야 한다.

---
다음: [03-commit.md](03-commit.md)
