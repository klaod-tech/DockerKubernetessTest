# 08. 도커 컴포즈로 컨테이너 실행 (교재 5.7)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch05/ex09/docker-compose.yml`, `work/ch05/ex10/docker-compose.yml`

## 핵심 개념
- **도커 컴포즈**: 여러 컨테이너의 빌드·네트워크·볼륨·실행 순서를 **YAML 파일 하나**(`docker-compose.yml`)에 적어 두고, 명령 한 줄로 모두 켜고 끈다.
- 06에서 `network create`, `run` 세 번을 따로 했던 것을 `docker compose up` 한 번으로 한다.

| 항목 | 뜻 |
|---|---|
| `services:` | 켤 컨테이너 목록. 서비스 이름이 곧 서로를 찾는 이름(`djangotest` 등)이 된다 |
| `build:` | 이미지를 빌드할 폴더 (그 안의 Dockerfile 사용) |
| `networks:` | 붙을 네트워크 |
| `depends_on:` | 이 서비스보다 **먼저** 켤 서비스 |
| `ports:` | `"호스트:컨테이너"` 포트 연결 |
| `environment:` | 환경 변수 (`-e`와 같음) |
| `volumes:` | `볼륨이름:컨테이너경로` |
| `restart: always` | 컨테이너가 멈추면 다시 켠다 |

---

## [명령 1] [server1] 도커 컴포즈 확인

```bash
docker compose version
```

- 실습 환경 구축 때 이미 설치되어 있으므로 버전만 확인한다(다시 설치하지 않는다).

**▼ 출력값 (예시)**
```
Docker Compose version v2.x.x
```

## [명령 2] [server1] ex09 만들기 (ex07 복사)

```bash
cd work/ch05
ls
cp -r ex07 ex09
ls
cd ex09
ls
```

- `myDjango03`, `myNginx03`, `myPostgres03`이 있다(06에서 만든 것과 같다).

## [파일] [server1] \~/work/ch05/ex09/docker-compose.yml

```bash
vim docker-compose.yml
```

```yaml
version: "3"

services:
  djangotest:
    build: ./myDjango03
    networks:
      - composenet01
    depends_on:
      - postgrestest
    restart: always

  nginxtest:
    build: ./myNginx03
    networks:
      - composenet01
    ports:
      - "80:80"
    depends_on:
      - djangotest
    restart: always

  postgrestest:
    build: ./myPostgres03
    networks:
      - composenet01
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: mysecretpassword
      POSTGRES_DB: postgres
    volumes:
      - composevol01:/var/lib/postgresql/data
    restart: always

networks:
  composenet01:

volumes:
  composevol01:
```

- 실행 순서: `postgrestest` → `djangotest` → `nginxtest` (`depends_on`).
- 맨 아래 `networks:`, `volumes:`는 컴포즈가 **새로 만들** 네트워크·볼륨 이름을 적는 곳이다.
- 들여쓰기는 **띄어쓰기 2칸**. 탭을 쓰면 오류가 난다.

## [명령 3] [server1] 빌드하고 실행

```bash
ls
docker compose up -d --build
docker container ls
```

- `up`: 파일에 적힌 서비스를 모두 켠다. `-d`: 뒤에서 실행. `--build`: 켜기 전에 이미지를 빌드한다.
- 컨테이너 이름은 `폴더명-서비스명-1`(예: `ex09-djangotest-1`)로 붙는다.
- 브라우저 `127.0.0.1:80` → django 로켓 화면.

## [명령 4] [server1] DB 연결 확인

```bash
docker container exec -it {ex09-djangotest-1 ID} /bin/bash
ls
python manage.py inspectdb
exit
```

## [명령 5] [server1] 내리기

```bash
docker compose down
```

- `down`: 컴포즈로 켠 컨테이너와 네트워크를 멈추고 **지운다**. 볼륨(`composevol01`)은 남는다.

## [명령 6] [server1] ex10 만들기 (ex08 복사, 로컬 PostgreSQL 사용)

```bash
cd ~/work/ch05
ls
cp -r ex08 ex10
ls
cd ex10
ls
```

- `myDjango04`(HOST=172.17.0.1), `myNginx04`가 있다. 07에서 설치한 가상머신의 PostgreSQL을 쓴다.

## [파일] [server1] \~/work/ch05/ex10/docker-compose.yml

```bash
vim docker-compose.yml
```

```yaml
version: "3"

services:
  djangotest:
    build: ./myDjango04
    networks:
      - composenet01
    restart: always

  nginxtest:
    build: ./myNginx04
    networks:
      - composenet01
    ports:
      - "80:80"
    depends_on:
      - djangotest
    restart: always

networks:
  composenet01:
```

- PostgreSQL이 컨테이너가 아니므로 `postgrestest` 서비스와 `volumes:`가 없다.

## [명령 7] [server1] 실행하고 확인

```bash
ls
docker compose up -d --build
docker container ls
docker container exec -it {ex10-djangotest-1 ID} /bin/bash
ls
python manage.py inspectdb
exit
```

- 브라우저 `127.0.0.1:80` → django 로켓 화면.

## [명령 8] [server1] 내리기

```bash
docker compose down
```

---
다음: [../chapter6/README.md](../chapter6/README.md)
