# 10장 오류와 해결 모음

문서별로 정리했다. 각 문서 맨 위의 "막히면" 링크로 들어온다.

## 01-prepare.md

| 상황 | 설명 |
|---|---|
| `postgresql.service could not be found` | 5장 07의 로컬 PostgreSQL을 설치하지 않았다. 5장 07을 먼저 한다. |
| `Active: active (exited)`라서 꺼진 것 같음 | `postgresql.service`는 묶음 서비스라 `exited`가 정상이다. 실제 DB는 `pg_lsclusters`에서 `online`인지 본다. |

## 02-django.md

| 상황 | 설명 |
|---|---|
| `docker push`가 `denied: requested access to the resource is denied` | ① `docker login` 안 함 ② 태그의 ID가 내 도커 허브 ID와 다름(책의 `eeveek8s`를 그대로 씀) ③ 저장소 이름 오타. |
| 파드가 `ErrImagePull` / `ImagePullBackOff` | yml의 `image:` 이름·태그가 도커 허브와 다르거나 저장소가 Private이다. Public으로 만든다. |
| 파드가 `1/2`에서 멈추고 django-web이 재시작 반복 | `kubectl logs {파드} -c django-web`으로 본다. DB 접속 실패면 아래 줄 참고. |
| `inspectdb`가 `connection to server at "10.0.2.4" ... failed` | PostgreSQL이 외부 접속을 막고 있다. 5장 07의 `listen_addresses = '*'`, `pg_hba.conf`의 `0.0.0.0/0` 줄을 확인하고 `sudo systemctl restart postgresql`. |
| `/test01`이 `404 Not Found` | 인그레스 미적용 또는 `rewrite-target: /$2`와 `path` 정규식 오타. |
| `/test01`이 `502 Bad Gateway` | nginx-d는 떴지만 django(8000)에 못 붙는다. default.conf가 `127.0.0.1:8000`인지, 이미지를 수정 **후** 다시 빌드·푸시했는지 확인한다. 같은 태그로 다시 올렸다면 파드를 지워 새로 받게 한다. |
| django 화면에 `DisallowedHost` | `settings.py`의 `ALLOWED_HOSTS = ['*']`인지 확인한다. |
| 이미지 다운로드가 `429 Too Many Requests` | 도커 허브 익명 다운로드 제한. 시간이 지나면 풀린다. |

## 03-flask.md

| 상황 | 설명 |
|---|---|
| `/test02`가 `502 Bad Gateway` | default.conf의 `listen 80`, `proxy_pass http://127.0.0.1:8001`인지 확인 후 다시 빌드·푸시. |
| 파드가 `0/2`에서 멈춤 | `kubectl describe pod {파드}`의 Events에서 이미지 이름을 확인한다. |

## 04-django-flask.md

| 상황 | 설명 |
|---|---|
| `/test01`에 Flask가 나옴(또는 반대) | 인그레스의 `service.name`이 바뀌었다. |
| `admission webhook "validate.nginx.ingress.kubernetes.io" denied ... path /test01... is already defined` | 02·03의 인그레스를 지우지 않았다. `kubectl get ingress` 후 지운다. |
