# 3장 오류와 해결 모음

문서별로 정리했다. 각 문서 맨 위의 "막히면" 링크로 들어온다.

## 01-prepare.md (3.1 사전 준비 사항)

| 상황 | 설명 |
|---|---|
| [명령 4] `gpg: cannot open '/etc/apt/keyrings/docker.gpg'` 또는 `No such file or directory` | 키를 저장할 `/etc/apt/keyrings` 폴더가 없다. [명령 3]의 폴더 이름이 `keyrings`인지 확인한다. |
| [명령 4] `curl: (22) The requested URL returned error: 404` | 주소가 틀렸다. 대소문자를 구분하므로 `linux`를 소문자로 쓴다. |
| [명령 5] 붙여 넣었더니 `>` 표시만 나오고 멈춤 | 따옴표가 하나 빠져 명령이 안 끝났다. `Ctrl + C`로 취소하고 세 줄을 다시 붙여 넣는다. |
| [명령 6] 파일 내용이 두 줄 이상이거나 깨짐 | [명령 5]를 여러 번 했다. `tee`는 덮어쓰므로 [명령 5]를 다시 한 번 실행하면 정리된다. |
| [명령 4] `File '/etc/apt/keyrings/docker.gpg' exists. Overwrite? (y/N)` | 전에 한 번 실행해서 키가 이미 있다. `y`를 입력한다. |

## 02-install-docker.md (3.2 도커 설치)

| 상황 | 설명 |
|---|---|
| [명령 2] `Unable to locate package docker-ce` | 도커 저장소 등록(01 [명령 5])이 안 되었거나 [명령 1] `apt-get update`를 안 했다. 01 [명령 6]으로 등록을 확인한다. |
| [명령 1] `NO_PUBKEY` 또는 `is not signed` | GPG 키가 없거나 깨졌다. 01 [명령 4]를 다시 하고 `Overwrite?`에 `y`. |
| [명령 4] `inactive (dead)` | `sudo systemctl start docker`로 켠다. |

## 03-hello-world.md (3.3 hello world)

| 상황 | 설명 |
|---|---|
| `permission denied while trying to connect to the Docker daemon socket` | 02 [명령 5]의 그룹 권한은 **다시 로그인해야** 적용된다. 02 [명령 6]처럼 `exit` 후 PuTTY로 다시 접속한다. 급하면 앞에 `sudo`를 붙인다. |
| `docker version`에 Client만 나오고 Server 부분이 오류 | 위와 같은 권한 문제이거나 도커 엔진이 꺼져 있다(02 [명령 4]). |
| `TLS handshake timeout` 등 pull 오류 | 가상머신 인터넷 연결 문제이다. `ping -c 3 google.com`으로 확인한다. |
