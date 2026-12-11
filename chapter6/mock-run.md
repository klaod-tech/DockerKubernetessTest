# 6장 모의 실행 기록

> **실제 VM에서 돌린 결과가 아니다.** 1\~3장(또는 `setting`)까지 끝낸 학생이 이 장 문서를 그대로 따라 했다고 가정한 예상 화면과 막힐 만한 곳이다. IP·ID·시간·해시는 사람마다 다르다.

## 실제로 돌려 본 것 (도커 없이)
| 문서 | 돌려 본 것 | 결과 |
|---|---|---|
| 01 | flask 3.0.0, 문서의 `main.py` → `python main.py` | `127.0.0.1:8001` → `hello world!` |
| 02 | gunicorn `--bind 0.0.0.0:8001 main:app` + 문서의 Nginx `default.conf`(listen 81, upstream → flasktest:8001) | Nginx 81번으로 `hello world!` |

## 판정 요약
| 문서 | 판정 | 주의 |
|---|---|---|
| 01-flask-hello | 통과 (실행 확인) | 포트 포워딩 8001·81 추가 |
| 02-nginx-flask | 통과 (Nginx 설정 실행 확인) | 5장 `nginxtest`가 남아 있으면 이름 충돌 → 먼저 지운다 |
| 03-compose | 통과 | 02 컨테이너가 81을 잡고 있으면 `port is already allocated` |

## 주요 화면
```text
(py3_11_6) eevee@myserver01:~/work/ch06/ex01/myapp$ python main.py
 * Running on http://127.0.0.1:8001
 * Running on http://10.0.2.4:8001
eevee@myserver01:~/work/ch06/ex03$ docker compose up -d --build
 ✔ Container ex03-flasktest-1  Started
 ✔ Container ex03-nginxtest-1  Started
```
