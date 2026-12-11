# 01. pyenv와 파이썬 가상 환경 (교재 5.1.1\~5.1.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 가상머신(호스트) 홈 폴더(`~`)에서 진행한다.

## 핵심 개념
- **pyenv**: 파이썬 버전을 여러 개 설치하고 골라 쓰게 해 주는 도구이다. 우분투 기본 파이썬(3.10)을 건드리지 않고 3.11.6을 따로 쓴다.
- **pyenv-virtualenv**: 버전 하나 위에 **가상 환경**(독립된 라이브러리 공간)을 만든다. 이 실습의 가상 환경 이름은 `py3_11_6`이다.
- 여기서 설치하는 django 등은 **가상머신에서 프로젝트를 만들고 시험해 보는 용도**이다. 컨테이너 안에는 Dockerfile이 따로 설치한다.

---

## [명령 1] [server1] 파이썬 빌드에 필요한 패키지 설치

```bash
sudo apt-get update; sudo apt-get install make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
```

- pyenv는 파이썬을 소스에서 직접 빌드한다. 그때 필요한 컴파일러와 라이브러리를 미리 설치한다.
- 한 줄로 붙여 넣는다. `[Y/n]`이 나오면 `y`.

## [명령 2] [server1] pyenv 설치

```bash
curl https://pyenv.run | bash
```

- 설치 스크립트를 받아 바로 실행한다. `~/.pyenv` 폴더가 생긴다.
- 마지막에 `.bashrc`에 넣으라는 안내 문구가 나온다. [명령 4]에서 넣는다.

## [명령 3] [server1] 숨김 파일 확인

```bash
ls -al
```

- `-a`: `.`으로 시작하는 숨김 파일까지 보여 준다. `.bashrc`와 `.pyenv`가 있으면 된다.

## [파일] [server1] \~/.bashrc (맨 아래에 추가)

```bash
vim .bashrc
```

```bash
export PYENV_ROOT="$HOME/.pyenv"
command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

- 기존 내용은 그대로 두고, 파일 **맨 끝**(`Shift + G`로 이동 → `o`로 새 줄)에 네 줄을 추가 → `:wq`.
- 1줄: pyenv 설치 위치. 2줄: `pyenv` 명령을 찾을 수 있게 PATH에 넣는다.
- 3줄: pyenv를 켠다. 4줄: 가상 환경 기능(`pyenv activate`)을 켠다.

## [명령 4] [server1] 셸 다시 시작하고 확인

```bash
exec $SHELL
pyenv
```

- `exec $SHELL`: 바뀐 `.bashrc`를 읽도록 셸을 새로 띄운다.
- `pyenv`만 치면 버전과 사용법이 나오면 성공이다.

**▼ 출력값 (일부)**
```
pyenv 2.x.x
Usage: pyenv <command> [<args>]
```

## [명령 5] [server1] 파이썬 3.11.6 설치

```bash
pyenv install --list
pyenv install 3.11.6
pyenv versions
```

- `install --list`: 설치할 수 있는 버전 목록(아주 길다). 3.11.6이 있는지만 본다.
- `install 3.11.6`: 소스를 받아 빌드한다. **몇 분 걸린다.** 멈춘 것처럼 보여도 기다린다.
- `versions`: 설치된 버전 목록. `3.11.6`이 보이면 된다.

## [명령 6] [server1] 가상 환경 만들고 켜기

```bash
pyenv virtualenv 3.11.6 py3_11_6
pyenv versions
pyenv activate py3_11_6
```

- `virtualenv 버전 이름`: 3.11.6으로 `py3_11_6` 가상 환경을 만든다.
- `activate 이름`: 가상 환경을 켠다. 프롬프트 앞에 `(py3_11_6)`이 붙는다.

## [명령 7] [server1] 라이브러리 설치 (가상 환경 안)

```bash
pip install django
pip install gunicorn
pip install psycopg2-binary
```

- `django`: 웹 프레임워크. `gunicorn`: 웹 서버(Nginx)와 django를 이어 주는 프로그램. `psycopg2-binary`: 파이썬에서 PostgreSQL에 접속하는 라이브러리.

## [명령 8] [server1] 설치 확인 (파이썬 안)

```bash
python
```

```python
import django
import gunicorn
import psycopg2
django.__version__
gunicorn.__version__
psycopg2.__version__
quit()
```

- 오류 없이 불러와지고 버전이 출력되면 된다. 버전 숫자는 설치한 날에 따라 다르다.

## [명령 9] [server1] 가상 환경 끄기

```bash
source deactivate
```

- 프롬프트 앞의 `(py3_11_6)`이 사라진다.

---
다음: [02-tree-portforward.md](02-tree-portforward.md)
