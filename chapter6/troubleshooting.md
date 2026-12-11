# 6장 오류와 해결 모음

문서별로 정리했다. 각 문서 맨 위의 "막히면" 링크로 들어온다.

## 01-flask-hello.md

| 상황 | 설명 |
|---|---|
| 브라우저 `127.0.0.1:8001`이 안 열림 | 8001 포트 포워딩이 없거나 게스트 IP가 다르다. |
| `ModuleNotFoundError: No module named 'flask'` | 가상 환경을 안 켰다. `pyenv activate py3_11_6` 후 실행한다. |
| `Address already in use` | 8001을 쓰는 프로그램이 켜져 있다. 앞에서 켠 `python main.py`를 `Ctrl + C`로 끈다. |

## 02-nginx-flask.md

| 상황 | 설명 |
|---|---|
| `Conflict. The container name "/nginxtest" is already in use` | 5장의 `nginxtest`가 남아 있다. `docker container rm nginxtest`로 지운다. |
| 브라우저 `502 Bad Gateway` | `flasktest` 이름·네트워크를 확인한다. `docker container logs {flasktest ID}`에 `Failed to find attribute 'app'`이 있으면 `main.py`의 `app` 이름이나 `main:app` 철자가 틀렸다. |
| `127.0.0.1:80`으로 들어갔더니 안 됨 | 6장 Nginx는 **81**번이다. |

## 03-compose.md

| 상황 | 설명 |
|---|---|
| `the attribute 'version' is obsolete` 경고 | 경고일 뿐이다. `version:` 줄을 지워도 된다. |
| `Bind for 0.0.0.0:81 failed: port is already allocated` | 02의 `nginxtest`가 아직 켜져 있다. 멈춘다. |
