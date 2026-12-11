# 04. 도커로 django 실행하기 (교재 5.3)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch05/ex02`, `work/ch05/ex03`

## 핵심 개념
- 순서: **① 가상머신에서 django 프로젝트 만들기 → ② requirements.txt → ③ Dockerfile → ④ 이미지 빌드 → ⑤ 컨테이너 실행**.
- **requirements.txt**: 이미지 안에 설치할 파이썬 라이브러리 목록.
- **Dockerfile**: 이미지를 만드는 순서를 적은 파일.

| 명령 | 하는 일 |
|---|---|
| `FROM` | 시작할 기본 이미지 |
| `WORKDIR` | 이미지 안에서 작업할 폴더로 이동(없으면 만듦) |
| `COPY . .` | 호스트의 현재 폴더 내용을 이미지의 현재 폴더로 복사 |
| `RUN` | **이미지를 만들 때** 실행할 명령 (설치 등) |
| `CMD` | **컨테이너를 켤 때** 실행할 명령 |
| `EXPOSE` | 컨테이너가 쓰는 포트를 적어 둠 |

---

## [명령 1] [server1] 실습 폴더 ex02 (호스트)

```bash
ls
cd work/
ls
cd ch05
ls
mkdir ex02
cd ex02
```

## [명령 2] [server1] django 프로젝트 만들기

```bash
pyenv activate py3_11_6
django-admin startproject myapp
ls
tree ./
```

- `django-admin startproject myapp`: `myapp`이라는 django 프로젝트(폴더)를 만든다.

**▼ 출력값 (tree)**
```
./
└── myapp
    ├── manage.py
    └── myapp
        ├── asgi.py
        ├── __init__.py
        ├── settings.py
        ├── urls.py
        └── wsgi.py
```

## [파일] [server1] \~/work/ch05/ex02/myapp/myapp/settings.py (한 줄 수정)

```bash
cd myapp/myapp/
vim settings.py
```

```python
ALLOWED_HOSTS = ['*']
```

- 원래 `ALLOWED_HOSTS = []`인 줄을 찾아(`/ALLOWED` 검색) 위처럼 바꾼다.
- `'*'`: 어떤 주소로 들어와도 받는다는 뜻. 작은따옴표로 감싸야 한다.

## [명령 3] [server1] DB 초기화하고 실행해 보기

```bash
cd ..
ls
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

- `migrate`: django 기본 DB(`db.sqlite3`)에 필요한 표를 만든다. `OK`가 여러 줄 나온다.
- `runserver 0.0.0.0:8000`: 개발용 서버를 8000번 포트로 켠다. `0.0.0.0`은 바깥 접속도 받는다는 뜻.

## [단계 1] [윈도우] 브라우저 확인
- 윈도우 브라우저에서 `127.0.0.1:8000` → django 로켓 화면이 나오면 성공.
- 확인 후 PuTTY에서 `Ctrl + C`로 서버를 끈다.

```bash
source deactivate
```

## [명령 4] [server1] ex03 만들기 (ex02 복사)

```bash
cd ~/work/ch05/
ls
cp -r ex02 ex03
ls
cd ex03
tree ./ -L 3
```

- `cp -r`: 폴더를 안의 내용까지 통째로 복사한다.
- `tree -L 3`: 3단계 깊이까지만 보여 준다.

## [파일] [server1] \~/work/ch05/ex03/requirements.txt

```bash
vim requirements.txt
cat requirements.txt
```

```text
django==4.2.7
```

## [파일] [server1] \~/work/ch05/ex03/Dockerfile

```bash
vim Dockerfile
```

```dockerfile
FROM python:3.11.6

WORKDIR /usr/src/app

COPY . .

RUN python -m pip install --upgrade pip
RUN pip install -r requirements.txt

WORKDIR ./myapp
CMD python manage.py runserver 0.0.0.0:8000
EXPOSE 8000
```

- `python:3.11.6` 이미지에서 시작 → `/usr/src/app`에 ex03 내용을 복사 → pip로 django 설치 → `myapp` 폴더에서 runserver 실행.

```bash
ls
```

**▼ 출력값**
```
Dockerfile  myapp  requirements.txt
```

## [명령 5] [server1] 이미지 빌드

```bash
docker image build . -t myweb01
docker image ls
```

- `build .`: 지금 폴더(Dockerfile이 있는 곳)를 재료로 이미지를 만든다. `-t myweb01`: 이미지 이름(태그).
- `docker image ls`에 `myweb01`(약 1GB)이 보이면 된다.

## [명령 6] [server1] 컨테이너 실행

```bash
docker container run -d -p 8000:8000 myweb01
docker container ls
```

- `-d`: 뒤에서 실행. `-p 호스트포트:컨테이너포트`: 가상머신 8000번으로 온 요청을 컨테이너 8000번으로 넘긴다.

## [단계 2] [윈도우] 브라우저 확인
- 윈도우 브라우저 `127.0.0.1:8000` → 같은 로켓 화면이 나오면 컨테이너로 실행된 것이다.
- 흐름: 윈도우 `127.0.0.1:8000` → (VirtualBox) 가상머신 `:8000` → (도커 `-p`) 컨테이너 `:8000`.

## [명령 7] [server1] 컨테이너 IP 확인

```bash
docker network inspect bridge | grep IPv4Address
```

- 기본 네트워크(bridge)에 붙은 컨테이너의 IP를 본다(예: `172.17.0.2/16`).

---
다음: [05-nginx-django.md](05-nginx-django.md)
