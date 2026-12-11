# 01. 사전 준비 사항 (교재 3.1)

> 막히면 [troubleshooting.md](troubleshooting.md)
> PuTTY로 접속한 상태(`eevee@myserver01:~$`)에서 진행한다.
> ⚠️ **이 PC에는 도커가 이미 설치되어 있다**(`../setting/01-docker.md`로 구축). 아래 명령은 다시 실행해도 되지만, 쿠버네티스가 같은 containerd를 쓰고 있어서 **버전이 바뀌면 안 된다.** 각 명령 아래 ⚠️ 표시를 꼭 지킨다.

## 핵심 개념
- 우분투 기본 저장소의 도커는 오래된 버전이다. 그래서 **도커 공식 저장소**를 apt에 등록하고 거기서 설치한다.
- 등록 순서: ① 필요한 도구 설치 → ② 도커 저장소의 **GPG 키**(진짜 도커 파일인지 확인하는 서명 키) 저장 → ③ 저장소 주소 등록.

---

## [명령 1] [server1] 패키지 목록 갱신

```bash
sudo apt-get update
```

- `apt-get update`: 설치할 수 있는 패키지 목록을 최신으로 받아 온다. 설치 전에 항상 먼저 한다.

## [명령 2] [server1] 필요한 도구 설치

```bash
sudo apt-get install ca-certificates curl gnupg lsb-release
```

- `ca-certificates`: https 접속에 필요한 인증서 모음이다.
- `curl`: 인터넷에서 파일을 내려받는 도구이다. [명령 4]에서 GPG 키를 받는다.
- `gnupg`: GPG 키를 다루는 도구이다.
- `lsb-release`: 우분투 버전 이름(22.04는 `jammy`)을 알려 주는 도구이다.
- 대부분 이미 설치되어 있어 `is already the newest version`이 나와도 정상이다.

## [명령 3] [server1] 키 보관 폴더 만들기

```bash
sudo mkdir -m 0755 -p /etc/apt/keyrings
```

- `mkdir -m 0755`: 폴더를 만들면서 권한을 `0755`(모두 읽기 가능)로 정한다.
- `-p`: 폴더가 이미 있어도 오류를 내지 않는다.

## [명령 4] [server1] 도커 GPG 키 받기

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

- 주소는 대소문자를 구분한다. `linux`는 소문자로 쓴다.

- `curl -fsSL 주소`: 주소의 파일을 조용히(`-s`) 받고, 오류면 멈추며(`-f`), 이동 주소를 따라간다(`-L`).
- `| sudo gpg --dearmor`: 받은 글자 형식의 키를 apt가 읽는 이진 형식으로 바꾼다.
- `-o /etc/apt/keyrings/docker.gpg`: 바꾼 키를 이 경로에 저장한다.
- ⚠️ 이미 키 파일이 있어서 `File '/etc/apt/keyrings/docker.gpg' exists. Overwrite? (y/N)`라고 묻는다. 같은 키라서 `y`든 `N`이든 결과는 같다. 그대로 `y` 입력.

## [명령 5] [server1] 도커 저장소 등록

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

- 세 줄을 한 번에 붙여 넣는다. 줄 끝 `\`는 "다음 줄에 이어짐"이라는 뜻이다.
- `$(dpkg --print-architecture)`: CPU 종류(`amd64`)로 바뀐다.
- `signed-by=...docker.gpg`: [명령 4]에서 저장한 키로 이 저장소를 확인하라는 뜻이다.
- `$(lsb_release -cs)`: 우분투 버전 이름(`jammy`)으로 바뀐다.
- `| sudo tee /etc/apt/sources.list.d/docker.list`: 만든 한 줄을 apt 저장소 목록 파일로 저장한다.
- `> /dev/null`: 화면에 같은 내용이 또 찍히지 않게 버린다. 그래서 **아무 출력이 없는 것이 정상**이다.

## [명령 6] [server1] 등록 확인

```bash
cat /etc/apt/sources.list.d/docker.list
```

**▼ 출력값**
```
deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu jammy stable
```

---
다음: [02-install-docker.md](02-install-docker.md)
