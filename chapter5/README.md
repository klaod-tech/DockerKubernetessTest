# 5장: 도커를 활용한 django 실행

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 5장
> 공식 예제: https://github.com/losskatsu/DockerKubernetes (`work/ch05/ex01~ex10`)
> 범위: **pyenv 가상 환경 → YAML 기초 → django 이미지·컨테이너 → Nginx + gunicorn + django → PostgreSQL 연동(컨테이너·로컬) → 도커 컴포즈**
> 이전: [../chapter4/README.md](../chapter4/README.md) / 다음: [../chapter6/README.md](../chapter6/README.md)

> 실습 환경: `ubuntu-server01`에 PuTTY로 접속한 상태. 웹 접속 확인은 **윈도우 브라우저**에서 한다(포트 포워딩 필요, 02 참고).

## 문서 읽는 법 (5장)
- 프롬프트 앞의 `(py3_11_6)`는 파이썬 가상 환경이 켜져 있다는 뜻이다.
- `[파일] 경로` 블록은 공식 예제 저장소의 같은 경로 파일과 내용이 같다. vim으로 만들 때 그대로 입력한다.
- 실습 폴더는 앞 실습 폴더를 `cp -r`로 복사해서 이어 간다. 폴더 이름이 자주 바뀌므로 각 문서의 폴더 구조 표를 먼저 본다.

## 진행 순서
| 순서 | 문서 | 내용 | 실습 폴더 | 교재 |
|---|---|---|---|---|
| 1 | [01-pyenv.md](01-pyenv.md) | pyenv 설치, 파이썬 3.11.6 가상 환경, django·gunicorn·psycopg2 설치 | - | 5.1.1\~5.1.2 |
| 2 | [02-tree-portforward.md](02-tree-portforward.md) | tree 설치, 8000·80번 포트 포워딩 | - | 5.1.3\~5.1.4 |
| 3 | [03-yaml.md](03-yaml.md) | YAML 파일을 파이썬으로 읽어 보기 | ex01 | 5.2 |
| 4 | [04-django-container.md](04-django-container.md) | django 프로젝트 → 이미지 빌드 → 컨테이너 실행 | ex02, ex03 | 5.3 |
| 5 | [05-nginx-django.md](05-nginx-django.md) | Nginx 컨테이너, gunicorn으로 Nginx–django 연결 | ex04, ex05 | 5.4 |
| 6 | [06-postgres-container.md](06-postgres-container.md) | PostgreSQL 컨테이너까지 3개 연결 | ex06, ex07 | 5.5 |
| 7 | [07-local-postgres.md](07-local-postgres.md) | 가상머신에 직접 설치한 PostgreSQL과 연결 | ex08 | 5.6 |
| 8 | [08-compose.md](08-compose.md) | 도커 컴포즈로 한 번에 실행 | ex09, ex10 | 5.7 |
| - | [troubleshooting.md](troubleshooting.md) | 문서별 오류와 주의사항 | | |
| - | [mock-run.md](mock-run.md) | 모의 실행 기록(예상 화면, 실제로 돌려 본 부분) |  |  |

## 실습 폴더 한눈에 (`~/work/ch05`)
| 폴더 | 들어 있는 것 | 만드는 곳 |
|---|---|---|
| ex01 | `yaml_practice.yml` | 03 |
| ex02 | django 프로젝트 `myapp` | 04 |
| ex03 | ex02 + `requirements.txt` + `Dockerfile` (runserver) | 04 |
| ex04 | Nginx `Dockerfile` | 05 |
| ex05 | `myDjango02`(gunicorn) + `myNginx02`(default.conf) | 05 |
| ex06 | PostgreSQL `Dockerfile` | 06 |
| ex07 | `myDjango03`(DB=postgrestest) + `myNginx03` + `myPostgres03` | 06 |
| ex08 | `myDjango04`(DB=172.17.0.1) + `myNginx04` | 07 |
| ex09 | ex07 + `docker-compose.yml` | 08 |
| ex10 | ex08 + `docker-compose.yml` | 08 |

## 이미지·컨테이너·네트워크 이름 한눈에
| 문서 | 이미지 | 컨테이너 이름 | 네트워크 | 접속 주소 (윈도우) |
|---|---|---|---|---|
| 04 | `myweb01` | (자동) | bridge | `127.0.0.1:8000` |
| 05 | `mynginx01` | (자동) | bridge | `127.0.0.1:80` |
| 05 | `myweb02`, `mynginx02` | `djangotest`, `nginxtest` | `mynetwork02` | `127.0.0.1:80` |
| 06 | `mypostgres03`, `myweb03`, `mynginx03` | `postgrestest`, `djangotest`, `nginxtest` | `mynetwork03` | `127.0.0.1:80` |
| 07 | `myweb04`, `mynginx04` | `djangotest`, `nginxtest` | `mynetwork04` | `127.0.0.1:80` |
| 08 | (컴포즈가 만듦) | `ex09-...-1`, `ex10-...-1` | `ex09_composenet01` 등 | `127.0.0.1:80` |

## 커밋 지점
| 시점(문서) | 확인할 결과 | 커밋 메시지 예시 |
|---|---|---|
| 04 끝 | 브라우저 `127.0.0.1:8000`에 django 로켓 화면 | `5장 django 컨테이너 실행` |
| 05 끝 | 브라우저 `127.0.0.1:80`에 django 화면 (Nginx 경유) | `5장 Nginx-django 연동` |
| 07 끝 | `inspectdb` 정상 출력 | `5장 PostgreSQL 연동` |
| 08 끝 | `docker compose up`으로 같은 화면 | `5장 도커 컴포즈` |

- 레포에 올릴 때 `__pycache__/`, `db.sqlite3`는 `.gitignore`로 뺀다.

## 만들지 않은 절
| 절 | 이유 |
|---|---|
| 5.2.1 YAML의 개념, 5.7.1 도커 컴포즈의 개념 | 개념 설명만 있어 해당 문서의 핵심 개념에 짧게 적었다. |
| 5.8 정리 | 요약만 있다. |
