# 02. 깃허브 액션 (교재 11.3, 깃허브 액션)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch11/ex01/github-actions-practice`

## 핵심 개념
- **깃허브 액션**: 저장소에 push 같은 일이 생기면 깃허브의 가상머신(`ubuntu-latest`)에서 정해 둔 작업을 자동 실행한다.
- 작업 내용은 저장소의 `.github/workflows/*.yml`에 적는다(이 파일을 **워크플로**라고 부른다).
- 구조: `on`(언제) → `jobs`(무엇을) → `runs-on`(어디서) → `steps`(순서대로 할 일).

---

## [단계 1] [윈도우] 저장소 만들기
- 깃허브 오른쪽 위 `+` → **New repository**.
- Repository name: `github-actions-practice`, **Public** → **Create repository**.

## [단계 2] [윈도우] 워크플로 화면 열기
- 저장소의 **Actions** 탭 → **set up a workflow yourself**.
- `github-actions-practice/.github/workflows/main.yml` 편집 화면이 열린다.

## [파일] [server1] .github/workflows/main.yml (깃허브 웹 편집기)

```yaml
name: HelloWorld

on: [push]

jobs:
  echo:
    runs-on: ubuntu-latest
    steps:
    - name: hello
      run: echo "Hello, Github Actions!"
```

- `name`: 워크플로 이름.
- `on: [push]`: push가 있을 때마다 실행한다.
- `echo`: 작업(job) 이름. `runs-on: ubuntu-latest`에서 돈다.
- `steps`의 `run`: 실행할 셸 명령.

## [단계 3] [윈도우] 커밋
- 오른쪽 위 **Commit changes...** → 다시 **Commit changes**.

## [단계 4] [윈도우] 결과 확인
- **Actions** 탭 → `Create main.yml` → `echo` → `hello` 단계를 펼친다.

**▼ 출력값**
```text
Run echo "Hello, Github Actions!"
Hello, Github Actions!
```

---

## [명령 1] [server1] ex01 폴더

```bash
cd work/
ls
mkdir ch11
ls
cd ch11
mkdir ex01
ls
cd ex01
```

## [단계 5] [윈도우] 저장소 주소 복사
- 저장소 **Code** 탭 → 초록 **Code** 버튼 → HTTPS 주소 복사.

## [명령 2] [server1] 저장소 내려받기

```bash
git clone https://github.com/{깃허브 ID}/github-actions-practice.git  # ★ 변경 (책: git clone https://깃허브.com/losskatsu/github-actions-practice.git)
ls
cd github-actions-practice/
ls -al
cd .github/workflows/
ls -al
cat main.yml
cd ../..
```

- `git clone`: 깃허브 저장소를 통째로 내 폴더에 복사한다.
- `ls -al`: 점(`.`)으로 시작하는 숨은 폴더(`.git`, `.github`)까지 보여 준다.

---

## [파일] [server1] \~/work/ch11/ex01/github-actions-practice/Dockerfile (11.3.2)

```bash
vim Dockerfile
```

```dockerfile
FROM python:3.11.2

WORKDIR /usr/src/app

COPY . .

RUN python -m pip install --upgrade pip
RUN pip install -r requirements.txt

WORKDIR ./myapp

CMD gunicorn main:app --bind 0.0.0.0:8001

EXPOSE 8001
```

- 10장 Flask Dockerfile과 같은 내용이다(파이썬 3.11.2).

## [파일] [server1] \~/work/ch11/ex01/github-actions-practice/requirements.txt

```bash
vim requirements.txt
```

```text
flask==2.3.1
gunicorn==20.1.0
```

## [파일] [server1] \~/work/ch11/ex01/github-actions-practice/myapp/main.py

```bash
mkdir myapp
cd myapp/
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

## [파일] [server1] \~/work/ch11/ex01/github-actions-practice/.github/workflows/flask-test.yml

```bash
cd ..
ls -al
cd .github/
ls
cd workflows/
ls
vim flask-test.yml
```

```yaml
name: Docker Test

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Set up Python
      uses: actions/setup-python@v3
      with:
        python-version: '3.11'

    - name: Build Flask Docker image
      run: docker image build -t myflask-test .

    - name: Run Flask Docker container
      run: docker container run -d --name myflask-ac -p 8001:8001 myflask-test

    - name: Test Flask app
      run: |
        sleep 10
        curl http://127.0.0.1:8001

    - name: Stop and remove Docker container
      run: |
        docker container stop myflask-ac
        docker container rm myflask-ac
```

- `on.push.branches: main`: main 브랜치에 push될 때만 실행한다.
- `uses: actions/checkout@v3`: 깃허브가 만들어 둔 "저장소 코드 내려받기" 액션. `@v3`는 액션 버전.
- `setup-python`: 파이썬 3.11을 준비한다.
- 그다음 단계에서 도커 이미지를 빌드 → 컨테이너 실행 → 10초 뒤 `curl`로 접속 테스트 → 컨테이너 정리.

## [명령 3] [server1] 올리기

```bash
cd ../../
ls -al
git branch
git remote
git add .
git commit -m "flask docker test"
git push
```

- `git branch`: 현재 브랜치(`* main`). `git remote`: 연결된 원격 저장소 이름(`origin`).
- `add` → 올릴 파일 고르기, `commit` → 기록 남기기, `push` → 깃허브로 보내기.
- `push` 때 Username(깃허브 ID)과 Password를 묻는다. ★ 변경: Password 자리에 깃허브 비밀번호가 아니라 **개인 액세스 토큰**을 넣는다(깃허브는 비밀번호 push를 막았다). 만드는 곳: 깃허브 Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token, 권한 `repo`, `workflow` 체크. 토큰은 문서·레포에 적지 않는다.

**▼ 출력값**
```text
[main 2fc12b0] flask docker test
 4 files changed, 62 insertions(+)
To https://github.com/{깃허브 ID}/github-actions-practice.git
   eb3e4b5..f80a314  main -> main
```

## [단계 6] [윈도우] 결과 확인
- **Actions** 탭 → `flask docker test` → `build` → `Test Flask app` 단계에 `hello world!`가 보이면 성공.

---
다음: [03-argocd-install.md](03-argocd-install.md)
