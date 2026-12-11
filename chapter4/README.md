# 4장: 도커 기초

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 4장
> 공식 예제: https://github.com/losskatsu/DockerKubernetes (`work/ch04/ex01`)
> 범위: **이미지 내려받기 → 컨테이너 실행·정지·삭제 → 컨테이너를 이미지로 저장(commit) → 컨테이너 네트워크 → 파일 복사 → PostgreSQL로 보는 스토리지(볼륨·바인드 마운트·tmpfs)**
> 이전: [../chapter3/README.md](../chapter3/README.md) / 다음: [../chapter5/README.md](../chapter5/README.md)

> 실습 환경: `ubuntu-server01`에 PuTTY로 접속한 상태. **터미널 2개**를 쓴다(02 [단계 1]에서 연다).

## 문서 읽는 법 (4장)
- 명령 앞에 **어느 창(터미널 1·2)에서, 어디서** 치는지 적었다. 프롬프트로 지금 위치를 구분한다.

| 프롬프트 | 지금 위치 |
|---|---|
| `eevee@myserver01:~$` | 가상머신(호스트) |
| `root@67f64db65b10:/#` (@ 뒤는 컨테이너 ID) | 컨테이너 안 |
| `postgres=#`, `test01=#` | 컨테이너 안의 PostgreSQL(psql) |

- `{컨테이너 ID}`, `{이미지 ID}`는 **내 화면의 값**으로 바꿔 넣는다. ID는 겹치지 않으면 앞 몇 글자만 써도 된다(예: `67f6`).
- psql에서 Enter로 줄을 나눈 SQL은 `;`를 만날 때 실행된다.

## 진행 순서
| 순서 | 문서 | 내용 | 교재 |
|---|---|---|---|
| 1 | [01-image-pull.md](01-image-pull.md) | 도커 허브, 이미지 내려받기·목록 | 4.1\~4.2 |
| 2 | [02-container-basic.md](02-container-basic.md) | 컨테이너 실행·목록·정지·시작·접속·삭제, 이미지 삭제 | 4.2 |
| 3 | [03-commit.md](03-commit.md) | 컨테이너에 프로그램 설치 후 새 이미지로 저장 | 4.2 |
| 4 | [04-network.md](04-network.md) | 컨테이너 네트워크 (bridge·host·none) | 4.3 |
| 5 | [05-copy-file.md](05-copy-file.md) | 호스트 ↔ 컨테이너 파일 복사 | 4.4 |
| 6 | [06-postgres.md](06-postgres.md) | PostgreSQL 컨테이너, 삭제하면 데이터도 사라짐 | 4.4 |
| 7 | [07-volume.md](07-volume.md) | 볼륨으로 데이터 유지 | 4.4 |
| 8 | [08-bind-mount.md](08-bind-mount.md) | 바인드 마운트 (호스트 폴더 연결) | 4.4 |
| 9 | [09-tmpfs.md](09-tmpfs.md) | tmpfs 마운트 (메모리에 저장) | 4.4 |
| - | [troubleshooting.md](troubleshooting.md) | 문서별 오류와 주의사항 | |
| - | [mock-run.md](mock-run.md) | 모의 실행 기록(예상 화면, 실제로 돌려 본 부분) |  |

## 커밋 지점
| 시점(문서·명령) | 확인할 결과 | 커밋 메시지 예시 |
|---|---|---|
| 05 끝 | `~/work/ch04/ex01`에 `test01.txt`, `test02.txt` | `4장 컨테이너 기초, 파일 복사` |
| 09 끝 | 문서 전체 | `4장 도커 스토리지` |

- 레포에 올릴 실습 파일은 `work/ch04/ex01/test01.txt`, `test02.txt`뿐이다(공식 예제 저장소와 같다).

## 만들지 않은 절
| 절 | 이유 |
|---|---|
| 4.1 도커 기초 개념 | 개념 설명만 있어 01의 핵심 개념 표에 짧게 적었다. |
