# 10장: 쿠버네티스를 활용한 웹 서비스 배포

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 10장
> 공식 예제: https://github.com/losskatsu/DockerKubernetes (`work/ch10/ex01~ex03`)
> 범위: **도커 허브에 이미지 올리기 → django·Flask를 디플로이먼트·서비스·인그레스로 배포 → 둘을 한 인그레스로 함께 배포**
> 이전: [../chapter9/README.md](../chapter9/README.md) / 다음: [../chapter11/README.md](../chapter11/README.md)

> 5·6장에서 만든 django·Flask·Nginx 폴더를 복사해서 쓴다. 이미지는 myserver01에서 빌드해 **도커 허브**에 올리고, 워커 노드가 거기서 내려받는다.
> 9장 07(MetalLB)·08(인그레스)과 포트 포워딩 `2000 → 10.0.2.20:80`이 되어 있어야 한다.

## 진행 순서
| 순서 | 문서 | 내용 | 실습 폴더 | 교재 |
|---|---|---|---|---|
| 1 | [01-prepare.md](01-prepare.md) | 도커 허브 가입, PostgreSQL 동작 확인 | - | 10.1 |
| 2 | [02-django.md](02-django.md) | django·Nginx 이미지 → 디플로이먼트·서비스·인그레스 | ex01 | 10.2 |
| 3 | [03-flask.md](03-flask.md) | Flask·Nginx 이미지 → 디플로이먼트·서비스·인그레스 | ex02 | 10.3 |
| 4 | [04-django-flask.md](04-django-flask.md) | 인그레스 하나로 `/test01`=django, `/test02`=Flask | ex03 | 10.4 |
| - | [troubleshooting.md](troubleshooting.md) | 문서별 오류와 주의사항 | | |
| - | [mock-run.md](mock-run.md) | 모의 실행 기록(예상 화면, 실제로 돌려 본 부분) |  |  |

## 이미지 이름 한눈에
| 이미지 | 태그 | 만드는 곳 | 원본 폴더 |
|---|---|---|---|
| `mydjango_ch10` | 0.2 | 02 | ch05/ex08/myDjango04 |
| `mynginxd_ch10` | 0.3 | 02 | ch05/ex08/myNginx04 → myNginx04d |
| `myflask_ch10` | 0.2 | 03 | ch06/ex02/myFlask02 |
| `mynginxf_ch10` | 0.3 | 03 | ch06/ex02/myNginx02f |
- 도커 허브에는 `{도커 허브 ID}/이미지:태그`로 올린다. 책의 ID는 `eeveek8s`이다.

## 커밋 지점
| 시점(문서) | 확인할 결과 | 커밋 메시지 예시 |
|---|---|---|
| 02 끝 | `127.0.0.1:2000/test01`에 django 로켓 화면 | `10장 django 배포` |
| 03 끝 | `127.0.0.1:2000/test02`에 `hello world!` | `10장 Flask 배포` |
| 04 끝 | 두 주소가 동시에 동작 | `10장 django·Flask 동시 배포` |

## 만들지 않은 부분
| 부분 | 이유 |
|---|---|
| 10.3.1 첫 번째 명령 묶음(`~/work/docker`, `~/work/k8s/ch10`에서 복사) | 이 책의 다른 부분과 폴더 구조가 맞지 않는 화면이다. 바로 뒤 10.3.2의 `ch06/ex02 → ch10/ex02` 복사가 실제로 쓰는 흐름이라 그쪽만 정리했다. |

---
다음: [../chapter11/README.md](../chapter11/README.md)
