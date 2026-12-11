# 6장: 도커를 활용한 Flask 실행

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 6장
> 공식 예제: https://github.com/losskatsu/DockerKubernetes (`work/ch06/ex01~ex03`)
> 범위: **Flask 설치·hello world → Nginx + gunicorn + Flask 컨테이너 → 도커 컴포즈**
> 이전: [../chapter5/README.md](../chapter5/README.md) / 다음: [../chapter7/README.md](../chapter7/README.md)

> 5장 05·08과 흐름이 같다. 차이는 **django 대신 Flask**, 포트가 **8001(Flask)·81(Nginx)** 이라는 점이다.

## 진행 순서
| 순서 | 문서 | 내용 | 실습 폴더 | 교재 |
|---|---|---|---|---|
| 1 | [01-flask-hello.md](01-flask-hello.md) | Flask 설치, 8001·81 포트 포워딩, hello world | ex01 | 6.1 |
| 2 | [02-nginx-flask.md](02-nginx-flask.md) | Flask·Nginx 이미지 빌드, 컨테이너 연동 | ex02 | 6.2 |
| 3 | [03-compose.md](03-compose.md) | 도커 컴포즈로 실행 | ex03 | 6.3 |
| - | [troubleshooting.md](troubleshooting.md) | 문서별 오류와 주의사항 | | |
| - | [mock-run.md](mock-run.md) | 모의 실행 기록(예상 화면, 실제로 돌려 본 부분) |  |  |

## 5장 django와 비교
| 항목 | 5장 django | 6장 Flask |
|---|---|---|
| 앱 포트 | 8000 | 8001 |
| Nginx 포트 | 80 | 81 |
| gunicorn 실행 대상 | `myapp.wsgi:application` | `main:app` |
| 컨테이너 이름 | `djangotest`, `nginxtest` | `flasktest`, `nginxtest` |
| 네트워크 | `mynetwork02` | `mynetwork02f` |

## 실습 폴더 한눈에 (`~/work/ch06`)
| 폴더 | 들어 있는 것 |
|---|---|
| ex01 | `myapp/main.py` |
| ex02 | `myFlask02`(main.py, requirements.txt, Dockerfile) + `myNginx02f`(default.conf, Dockerfile) |
| ex03 | ex02 복사 후 `myFlask03`, `myNginx03f`로 이름 변경 + `docker-compose.yml` |

## 커밋 지점
| 시점(문서) | 확인할 결과 | 커밋 메시지 예시 |
|---|---|---|
| 02 끝 | 브라우저 `127.0.0.1:81`에 `hello world!` | `6장 Nginx-Flask 연동` |
| 03 끝 | `docker compose up`으로 같은 화면 | `6장 도커 컴포즈` |

## 만들지 않은 절
없음 (6.1\~6.3 모두 문서로 만들었다).
