# 02. 도커 설치 (교재 3.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 01에 이어서 진행한다.
> ⚠️ **이 PC에는 도커가 이미 설치되어 있다**(`../setting/01-docker.md`로 구축). 아래 명령은 다시 실행해도 되지만, 쿠버네티스가 같은 containerd를 쓰고 있어서 **버전이 바뀌면 안 된다.** 각 명령 아래 ⚠️ 표시를 꼭 지킨다.

## 핵심 개념
| 패키지 | 하는 일 |
|---|---|
| `docker-ce` | 도커 엔진(서버, 데몬 `dockerd`) |
| `docker-ce-cli` | `docker` 명령어(클라이언트) |
| `containerd.io` | 실제로 컨테이너를 실행·관리하는 런타임 |
| `docker-buildx-plugin` | 이미지 빌드 확장 기능 (`docker buildx`) |
| `docker-compose-plugin` | 여러 컨테이너를 한 파일로 실행하는 도커 컴포즈 (`docker compose`, 5장에서 사용) |

---

## [명령 1] [server1] 패키지 목록 갱신

```bash
sudo apt-get update
```

- 01에서 등록한 도커 저장소의 목록을 받아 온다. 출력에 `download.docker.com` 줄이 보이면 등록된 것이다.

## [명령 2] [server1] 도커 설치

```bash
sudo apt-get install --no-upgrade docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin  # ★ 변경 (책: --no-upgrade 없음)
```

- ⚠️ **`--no-upgrade`를 빼지 않는다.** 이미 설치된 도커·containerd 버전을 건드리지 않고 `already installed`만 출력한다.
- ⚠️ 혹시 설치 중에 `Configuration file '/etc/containerd/config.toml' ... install the package maintainer's version?`처럼 **설정 파일을 바꿀지 묻는 화면이 나오면 반드시 `N`(지금 설정 유지)**. `Y`를 누르면 쿠버네티스 노드가 망가진다.
- ⚠️ `sudo apt upgrade`(전체 업그레이드)는 하지 않는다.

- 도커 엔진과 관련 도구 5개를 한 번에 설치한다.
- 이미 설치되어 있으면 `... is already the newest version`만 나오고 끝난다. `Do you want to continue? [Y/n]`가 나오면 `y` → Enter.

## [명령 3] [server1] 설치 확인

```bash
docker
```

- 옵션 없이 실행하면 사용법(명령 목록)이 나온다. 목록이 나오면 설치된 것이다.

**▼ 출력값 (일부)**
```
Usage:  docker [OPTIONS] COMMAND

A self-sufficient runtime for containers
...
```

## [명령 4] [server1] 도커 서비스 상태 확인

```bash
systemctl status docker
```

- `systemctl status docker`: 도커 엔진(데몬)이 실행 중인지 본다. `q`로 빠져나온다.

**▼ 출력값 (일부)**
```
● docker.service - Docker Application Container Engine
     Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
     Active: active (running)
```
- `active (running)`이면 작동 중이다.

## [명령 5] [server1] 내 계정에 도커 권한 주기

```bash
sudo usermod -aG docker $USER
```

- `usermod -aG docker`: 사용자를 `docker` 그룹에 추가한다(`-a` 기존 그룹 유지, `-G` 추가할 그룹).
- `$USER`: 지금 로그인한 사용자(`eevee`)로 바뀐다.
- 이렇게 하면 `docker` 명령 앞에 `sudo`를 안 붙여도 된다.

## [명령 6] [server1] 다시 로그인 (권한 적용)

```bash
exit
```

- 그룹 권한은 **다시 로그인해야** 적용된다. `exit`로 접속을 끊는다.
- PuTTY에서 `server1` 세션(`127.0.0.1` : `22`)으로 다시 접속한다.
- 다시 접속하기 번거로우면 `exit` 대신 `newgrp docker`를 입력해도 된다. 지금 창에만 바로 적용된다(새 창은 다시 로그인해야 함).
- 확인: `groups`를 입력하면 목록에 `docker`가 보인다.

**▼ 출력값 (`groups`)**
```
eevee adm cdrom sudo dip plugdev lxd docker
```

---
다음: [03-hello-world.md](03-hello-world.md)
