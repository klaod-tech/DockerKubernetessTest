# 03. YAML 기초 (교재 5.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch05/ex01/yaml_practice.yml`

## 핵심 개념
- **YAML**: 설정을 적는 텍스트 형식이다. 확장자는 `.yml` 또는 `.yaml`(차이 없음). 도커 컴포즈(08)와 쿠버네티스가 이 형식을 쓴다.
- 기본 구조는 `키: 값`이다. 파이썬으로 읽으면 **딕셔너리**가 된다.
- **들여쓰기**(띄어쓰기 2칸)로 안쪽 항목을 나타낸다. 탭은 쓰면 안 된다.
- `- `로 시작하는 줄은 **목록(리스트)의 한 항목**이다. 그 아래 들여쓴 줄은 같은 항목에 속한다.

---

## [명령 1] [server1] pyyaml 설치

```bash
pyenv activate py3_11_6
pip install pyyaml
```

- `pyyaml`: 파이썬에서 YAML을 읽고 쓰는 라이브러리.

## [명령 2] [server1] 설치 확인

```bash
python
```

```python
import yaml
quit()
```

```bash
source deactivate
```

## [명령 3] [server1] 실습 폴더 만들기

```bash
cd work/
ls
mkdir ch05
cd ch05/
mkdir ex01
cd ex01/
```

## [파일] [server1] \~/work/ch05/ex01/yaml_practice.yml

```bash
vim yaml_practice.yml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:latest
  - name: ubuntu
    image: ubuntu:latest
```

- 쿠버네티스 Pod 설정 모양을 흉내 낸 연습 파일이다.

## [명령 4] [server1] 파이썬으로 읽어 보기

```bash
pyenv activate py3_11_6
python
```

```python
import yaml
raw = open("/home/eevee/work/ch05/ex01/yaml_practice.yml", "r+")
data = yaml.load(raw, Loader=yaml.SafeLoader)
data
data['apiVersion']
data['kind']
data['metadata']
data['metadata']['name']
data['spec']
data['spec']['containers']
quit()
```

- `open(...)`: 파일을 연다. `yaml.load(..., Loader=yaml.SafeLoader)`: YAML을 파이썬 딕셔너리로 바꾼다.
- `data['키']`로 값을 꺼낸다. 안쪽 값도 딕셔너리라서 `data['metadata']['name']`처럼 이어서 꺼낸다.

**▼ 출력값 (마지막 줄)**
```
[{'name': 'nginx', 'image': 'nginx:latest'}, {'name': 'ubuntu', 'image': 'ubuntu:latest'}]
```
- `containers`는 `- `로 시작한 두 항목이 **리스트**가 되었고, 각 항목은 `name`·`image`를 가진 딕셔너리이다.

## [명령 5] [server1] 가상 환경 끄기

```bash
source deactivate
```

---
다음: [04-django-container.md](04-django-container.md)
