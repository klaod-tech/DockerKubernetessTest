# 5장 오류와 해결 모음

문서별로 정리했다. 각 문서 맨 위의 "막히면" 링크로 들어온다.

## 01-pyenv.md

| 상황 | 설명 |
|---|---|
| `pyenv: command not found` | `.bashrc`에 네 줄이 안 들어갔거나 `exec $SHELL`을 안 했다. `tail -4 ~/.bashrc`로 확인한다. |
| `pyenv install 3.11.6`에서 `BUILD FAILED` | [명령 1]의 패키지가 빠졌다. [명령 1]을 다시 하고 설치한다. |
| `pyenv activate` 시 `Failed to activate virtualenv` | `.bashrc`의 넷째 줄(`virtualenv-init`)이 빠졌다. |
| `source deactivate`가 안 됨 | 같은 일을 하는 `pyenv deactivate`를 쓴다. |
| 가상 환경의 django 버전이 4.2.7이 아님 | `pip install django`는 최신 버전을 받는다. 프로젝트 생성용이라 보통 문제없다. 컨테이너는 `requirements.txt`의 4.2.7로 설치된다. 똑같이 맞추려면 `pip install django==4.2.7`, `pip install gunicorn==21.2.0`, `pip install psycopg2-binary==2.9.9`로 버전을 정해 설치한다. |

## 02-tree-portforward.md

| 상황 | 설명 |
|---|---|
| 브라우저에서 `127.0.0.1:8000`이 안 열림 | 포트 포워딩의 게스트 IP가 가상머신 IP와 다르거나, 서버가 `0.0.0.0`이 아닌 `127.0.0.1`로 켜졌다. |
| 호스트 포트 80을 이미 씀 | 윈도우의 다른 프로그램(IIS 등)이 80을 쓰고 있다. 호스트 포트를 `8080` 등으로 바꾸고 브라우저에서 `127.0.0.1:8080`. |

## 03-yaml.md

| 상황 | 설명 |
|---|---|
| `yaml.scanner.ScannerError` | 들여쓰기에 탭이 섞였거나 칸 수가 어긋났다. vim에서 `:set list`로 탭(`^I`)을 찾는다. |
| `FileNotFoundError` | `open()` 경로가 틀렸다. `/home/eevee/...` 절대 경로를 확인한다. |

## 04-django-container.md

| 상황 | 설명 |
|---|---|
| 브라우저에 `DisallowedHost` | `settings.py`의 `ALLOWED_HOSTS = ['*']`를 안 바꿨다. 바꾼 뒤 **이미지를 다시 빌드**해야 컨테이너에 반영된다. |
| `Bind for 0.0.0.0:8000 failed: port is already allocated` | 8000번을 쓰는 컨테이너나 `runserver`가 아직 켜져 있다. `docker container ls`로 찾아 멈춘다. |
| 빌드 중 `pip install` 단계가 오래 걸림 | 처음엔 `python:3.11.6`(약 1GB)을 받느라 오래 걸린다. 정상이다. |

## 05-nginx-django.md

| 상황 | 설명 |
|---|---|
| 브라우저에 `502 Bad Gateway` | Nginx는 켜졌지만 django에 못 닿았다. 컨테이너 이름이 `djangotest`인지, 두 컨테이너가 같은 네트워크인지, django 컨테이너가 `Up`인지 확인한다(`docker container logs {ID}`). |
| nginxtest가 바로 꺼짐 (`Exited`) | `default.conf` 문법 오류이거나 `djangotest`를 못 찾았다. `docker container logs {ID}`로 확인한다. django를 **먼저** 켠다. |
| `Conflict. The container name "/djangotest" is already in use` | 같은 이름의 컨테이너가 남아 있다. `docker container rm djangotest nginxtest`로 지운 뒤 실행한다. 이후 06, 07에서도 같다. |

## 06-postgres-container.md

| 상황 | 설명 |
|---|---|
| `inspectdb`에서 `could not translate host name "postgrestest"` | PostgreSQL 컨테이너 이름이 다르거나 다른 네트워크에 있다. |
| `password authentication failed` | `settings.py`의 `PASSWORD`와 `POSTGRES_PASSWORD`가 다르다. 볼륨에 예전 비밀번호로 만든 DB가 남아 있어도 생긴다. |
| 빌드 중 `psycopg2` 설치 실패 (`pg_config executable not found`) | `python:3.11.6`(slim 아님) 이미지에는 필요한 라이브러리가 있어 보통 성공한다. 실패하면 `requirements.txt`를 `psycopg2-binary==2.9.9`로 바꾼다. |

## 07-local-postgres.md

| 상황 | 설명 |
|---|---|
| `cd /etc/postgresql/{버전}/main` 시 `No such file or directory` | `{버전}`을 숫자로 바꾸지 않았다. `ls /etc/postgresql/`에 나온 숫자를 넣는다. |
| `sudo -i -u postgres` 후 `psql`이 `connection to server ... failed: No such file or directory` | 설치는 됐지만 클러스터(실제 DB 서버)가 만들어지지 않은 경우이다. `ls /usr/lib/postgresql/`로 버전을 확인하고 `sudo pg_createcluster {버전} main --start`로 만든다. `pg_lsclusters`에서 Status가 `online`이면 된다. 이 경우 `/etc/postgresql/{버전}/main` 폴더도 이때 생긴다. `ls /usr/lib/postgresql/`가 비어 있으면 패키지가 제대로 안 깔린 것이므로 `sudo apt-get install --reinstall postgresql`로 다시 설치한다. |
| `apt-key is deprecated` 경고 | 경고일 뿐이다. `OK`가 나오면 다음으로 진행한다. |
| `inspectdb`에서 `Connection refused` | `postgresql.conf`의 `listen_addresses` 앞 `#`을 안 지웠거나 재시작을 안 했다. |
| `no pg_hba.conf entry for host "172.x.x.x"` | `pg_hba.conf`에 `0.0.0.0/0` 줄이 없다. 추가 후 재시작. |
| 위 방법으로도 로컬 PostgreSQL에 계속 연결이 안 됨 (대안, 책과 다름) | PostgreSQL을 컨테이너로 `mynetwork04`에 띄워 우회한다. `docker container run --name postgrestest --network mynetwork04 -e POSTGRES_PASSWORD=mysecretpassword --mount type=volume,source=myvolume04,target=/var/lib/postgresql/data -d mypostgres03` 실행 후 `settings.py`의 `HOST`를 `'postgrestest'`, `PORT`를 `5432`로 바꾸고 `myweb04`를 다시 빌드·실행한다. 이 경우 "로컬 PostgreSQL 연동" 실습은 아니게 된다. |
| docker0 IP가 `172.17.0.1`이 아님 | `ifconfig`의 docker0 값을 `HOST`에 쓰고 이미지를 다시 빌드한다. |

## 08-compose.md

| 상황 | 설명 |
|---|---|
| `the attribute 'version' is obsolete` 경고 | 최신 컴포즈는 `version:` 줄을 쓰지 않는다. 경고일 뿐이고 실행은 된다. 지워도 된다. |
| `yaml: line N: found character that cannot start any token` | 탭이 들어갔다. 띄어쓰기로 바꾼다. |
| `Bind for 0.0.0.0:80 failed: port is already allocated` | 05\~07의 `nginxtest`가 아직 켜져 있다. 멈춘다. |
| ex09에서 django가 계속 재시작 | PostgreSQL이 다 켜지기 전에 django가 먼저 접속하면 실패한다. `restart: always`라서 잠시 뒤 다시 켜지며 해결된다. |
