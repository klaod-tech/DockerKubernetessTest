# 5장 모의 실행 기록

> **실제 VM에서 돌린 결과가 아니다.** 1\~3장(또는 `setting`)까지 끝낸 학생이 이 장 문서를 그대로 따라 했다고 가정한 예상 화면과 막힐 만한 곳이다. IP·ID·시간·해시는 사람마다 다르다.

## 실제로 돌려 본 것 (클라우드 작업 공간, 도커 없이)
도커는 쓸 수 없어서, 컨테이너 안에서 실행되는 부분을 같은 버전으로 직접 실행했다.

| 문서 | 돌려 본 것 | 결과 |
|---|---|---|
| 01 | 파이썬 3.11 + django 4.2.7, gunicorn 20.1.0, psycopg2 2.9.9 설치 | 설치 성공 |
| 03 | `yaml_practice.yml`을 파이썬으로 읽기 | 문서의 출력값과 같음 |
| 04 | `startproject` → `ALLOWED_HOSTS` 수정 → `migrate` → `runserver` | 로켓 화면(`The install worked successfully!`) |
| 05 | gunicorn `myapp.wsgi:application` + 문서의 Nginx `default.conf`(upstream → djangotest:8000) | Nginx 80번으로 django 화면 |
| 07 | PostgreSQL 16: 비밀번호, `pg_hba.conf`의 `0.0.0.0/0` 줄, `listen_addresses = '*'` → 다른 IP로 django `inspectdb` | 접속 성공 |

## 판정 요약
| 문서 | 판정 | 주의 |
|---|---|---|
| 01-pyenv | 통과 | 파이썬 빌드에 5\~10분. 빌드 패키지([명령 1])를 빼먹으면 `No module named '_ssl'` 등 |
| 02-tree-portforward | 통과 | 포트 포워딩 8000·80 |
| 03-yaml | 통과 (실행 확인) | |
| 04-django-container | 통과 (앱 부분 실행 확인) | |
| 05-nginx-django | 통과 (Nginx 설정 실행 확인) | django 컨테이너를 **먼저** 띄워야 Nginx가 `host not found in upstream` 없이 뜬다 |
| 06-postgres-container | 통과 | |
| 07-local-postgres | 통과 (DB 접속 실행 확인) | 설치되는 PostgreSQL 버전이 책(16)과 다를 수 있어 `ls /etc/postgresql/`로 확인 |
| 08-compose | 통과 | `version` 줄 경고는 무시 |

## 주요 화면
```text
(py3_11_6) eevee@myserver01:~/work/ch05/ex02/myapp$ python manage.py migrate
  Applying sessions.0001_initial... OK
(py3_11_6) eevee@myserver01:~/work/ch05/ex02/myapp$ python manage.py runserver 0.0.0.0:8000
Starting development server at http://0.0.0.0:8000/
eevee@myserver01:~/work/ch05/ex05/myNginx02$ docker container run -d --name nginxtest --network mynetwork02 -p 80:80 mynginx02
eevee@myserver01:~$ docker container exec -it djangotest /bin/bash
root@...:/usr/src/app/myapp# python manage.py inspectdb
# This is an auto-generated Django model module.
```

## 주의할 곳
- gunicorn 20.1.0은 `setuptools`(pkg_resources)가 있어야 실행된다. 책의 `python:3.11.6` 이미지와 pyenv 가상 환경에는 기본으로 들어 있어서 문제없다. 다른 방법으로 만든 가상 환경에서 `No module named 'pkg_resources'`가 나오면 `pip install "setuptools<81"`.
- 07: `pg_hba.conf` 줄을 `127.0.0.1/32` 줄 밑에 넣고, `listen_addresses` 앞의 `#`을 꼭 지운다. 하나라도 빠지면 `connection refused` 또는 `no pg_hba.conf entry`.
