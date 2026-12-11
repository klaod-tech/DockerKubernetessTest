# 10장 모의 실행 기록

> **실제 VM에서 돌린 결과가 아니다.** 앞 장까지 끝낸 학생이 이 장 문서를 그대로 따라 했다고 가정한 예상 화면과 막힐 만한 곳이다. IP·ID·시간·파드 이름 뒤 글자는 사람마다 다르다.

## 실제로 돌려 본 것 (도커·쿠버네티스 없이)
같은 파드 안의 "nginx 컨테이너 → 127.0.0.1의 앱" 구조와 인그레스의 경로 바꾸기(`rewrite-target: /$2`)를 Nginx로 똑같이 만들어 실행했다.

| 돌려 본 것 | 결과 |
|---|---|
| django(gunicorn 8000) ← 문서의 `myNginx04d/default.conf`(listen 80, `proxy_pass http://127.0.0.1:8000`) | django 화면 |
| Flask(gunicorn 8001) ← 문서의 `myNginx02f/default.conf`(listen 80, `proxy_pass http://127.0.0.1:8001`) | `hello world!` |
| `/test01`, `/test01/`, `/test01/admin/login/` (path `/test01(/\|$)(.*)`) | 모두 200, django 화면·관리자 로그인 화면 |
| `/test02`, `/test02/` | 모두 200, `hello world!` |
| 규칙에 없는 주소 `/nothing` | 404 |
| django `settings.py`의 DB를 다른 IP의 PostgreSQL(외부 접속 허용 설정)로 → `inspectdb` | 접속 성공 |

## 판정 요약
| 문서 | 판정 | 주의 |
|---|---|---|
| 01-prepare | 통과 | 도커 허브 가입·메일 인증 |
| 02-django | 통과 (구조 실행 확인) | 태그의 ID를 내 도커 허브 ID로. 저장소는 Public |
| 03-flask | 통과 (구조 실행 확인) | |
| 04-django-flask | 통과 (경로 규칙 실행 확인) | 02·03 인그레스를 안 지우면 같은 경로 중복으로 거부됨 |

## 주요 화면
```text
eevee@myserver01:~/work/ch10/ex01/myDjango04$ docker push {도커 허브 ID}/mydjango_ch10:0.2
0.2: digest: sha256:f313... size: 3051
eevee@myserver01:~/work/ch10/ex01$ kubectl get pods
deploy-django-6dfd744bc7-dj24c   2/2   Running   0   104s
eevee@myserver01:~/work/ch10/ex03$ kubectl get ingress
django-flask-ingress   nginx   *   10.0.2.6   80   30s
(브라우저) 127.0.0.1:2000/test01 → django 로켓 화면
(브라우저) 127.0.0.1:2000/test02 → hello world!
```

## 주의할 곳
- `/test01`로 들어간 django 관리자 화면은 CSS가 깨져 보인다(정적 파일 주소가 `/static/...`이라 인그레스 규칙에 안 걸림). 책 실습 범위 밖이고 동작에는 문제없다.
- 파드가 `1/2`이면 거의 DB 접속 문제다 → 5장 07의 `pg_hba.conf`·`listen_addresses` 확인.
