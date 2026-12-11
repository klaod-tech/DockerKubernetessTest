# 01. 사전 준비 (교재 10.1)

> 막히면 [troubleshooting.md](troubleshooting.md)

## 핵심 개념
- 워커 노드(02·03)는 myserver01에서 빌드한 이미지를 직접 볼 수 없다. 그래서 **도커 허브**에 올리고 거기서 받게 한다.
- django는 myserver01에 직접 설치한 PostgreSQL(5장 07)에 접속한다.

---

## [단계 1] [윈도우] 도커 허브 가입
- 브라우저에서 `hub.docker.com` → **Register**(Sign up).
- 사용자 이름(= **도커 허브 ID**), 이메일, 비밀번호 입력 후 가입.

## [단계 2] [윈도우] 이메일 인증
- 가입한 메일함에 온 메일에서 **Verify email address**를 누른다.

## [단계 3] [윈도우] 로그인 확인
- 다시 `hub.docker.com`에 로그인하면 **Create a Repository** 메뉴가 보인다. 저장소는 02·03에서 만든다.

---

## [명령 1] [server1] PostgreSQL 동작 확인

```bash
sudo systemctl status postgresql.service
```

- `Active: active`가 보이면 된다. `q`로 나온다.

**▼ 출력값**
```text
● postgresql.service - PostgreSQL RDBMS
     Loaded: loaded (/lib/systemd/system/postgresql.service; enabled; ...)
     Active: active (exited) since ...
```

---
다음: [02-django.md](02-django.md)
