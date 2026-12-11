# 01. Flask 설치와 hello world (교재 6.1)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch06/ex01/myapp/main.py`

## 핵심 개념
- **Flask**: django보다 가벼운 파이썬 웹 프레임워크. 파일 하나(`main.py`)로 웹 서비스를 만들 수 있다.
- 먼저 가상머신에서 직접 실행해 코드가 동작하는지 보고, 02에서 컨테이너로 옮긴다.

---

## [명령 1] [server1] Flask 설치 (가상 환경)

```bash
pyenv activate py3_11_6
pip install flask
```

## [명령 2] [server1] 설치 확인

```bash
python
```

```python
import flask
from importlib.metadata import version
version('flask')
quit()
```

```bash
source deactivate
```

- `version('flask')`: 설치된 Flask 버전을 문자열로 보여 준다(예: `'3.0.0'` 이상).

## [단계 1] [윈도우] 포트 포워딩 추가 (VirtualBox)
- **도구** → **네트워크** → **NAT Networks** → `NatNetwork` → **Port Forwarding** → **+** 두 번.

| 이름 | 프로토콜 | 호스트 포트 | 게스트 IP | 게스트 포트 |
|---|---|---|---|---|
| Rule 4 | TCP | 8001 | 가상머신 IP | 8001 |
| Rule 5 | TCP | 81 | 가상머신 IP | 81 |

- **적용**. 이제 22·8000·80·8001·81 다섯 개가 연결되어 있다.

## [명령 3] [server1] 실습 폴더 만들기

```bash
ls
cd work/
ls
mkdir ch06
ls
cd ch06
mkdir ex01
ls
cd ex01/
mkdir myapp
ls
cd myapp/
```

## [파일] [server1] \~/work/ch06/ex01/myapp/main.py

```bash
vim main.py
```

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'hello world!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8001)
```

- `app = Flask(__name__)`: Flask 앱 객체를 만든다. 이 이름(`app`)을 02의 gunicorn이 찾는다(`main:app`).
- `@app.route('/')`: 주소 `/`로 들어오면 바로 아래 함수를 실행해 `hello world!`를 돌려준다.
- `app.run(host='0.0.0.0', port=8001)`: 파일을 직접 실행했을 때 모든 주소에서 8001번으로 받는다.

## [명령 4] [server1] 실행

```bash
pyenv activate py3_11_6
ls
python main.py
```

**▼ 출력값 (일부)**
```
 * Running on http://127.0.0.1:8001
 * Running on http://10.0.2.4:8001
Press CTRL+C to quit
```

## [단계 2] [윈도우] 브라우저 확인
- `127.0.0.1:8001` → `hello world!`가 보이면 성공.
- PuTTY에 접속 기록(`"GET / HTTP/1.1" 200`)이 찍힌다. `Ctrl + C`로 끈다.

```bash
source deactivate
```

---
다음: [02-nginx-flask.md](02-nginx-flask.md)
