# 02. 인그레스를 활용한 django 실행 (교재 10.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch10/ex01`

## 핵심 개념
- 파드 하나에 컨테이너 2개(**nginx-d** 80번 + **django-web** 8000번)를 넣는다. 같은 파드 안 컨테이너는 `127.0.0.1`로 서로 통신한다.
- 그래서 5장에서 쓰던 `upstream`(다른 컨테이너 이름으로 찾아가기)을 빼고 `proxy_pass http://127.0.0.1:8000`으로 바꾼다.
- django가 쓰는 DB 주소는 myserver01의 IP `10.0.2.4`로 바꾼다(파드는 다른 노드에서 돌기 때문).
- 흐름: 브라우저 `127.0.0.1:2000/test01` → 인그레스 컨트롤러 → `django-service`(80) → 파드의 nginx-d(80) → django-web(8000) → PostgreSQL(10.0.2.4:5432)

---

## [명령 1] [server1] ex01 폴더 만들기 (10.2.1)

```bash
cd work/
ls
mkdir ch10
ls
cd ch10
mkdir ex01
ls
cd ex01
pwd
```

**▼ 출력값**
```text
/home/eevee/work/ch10/ex01
```

## [명령 2] [server1] 5장 폴더 복사

```bash
cd
cd work/ch05/ex08/
ls
cp -r ./ /home/eevee/work/ch10/ex01
cd
cd work/ch10/ex01/
ls
mv myNginx04 myNginx04d
ls
```

- `cp -r ./ 경로`: 현재 폴더(ex08) 안의 내용 전체를 ex01로 복사한다.
- Nginx 폴더는 Flask용과 구분하려고 이름 끝에 `d`(django)를 붙인다.

**▼ 출력값**
```text
myDjango04  myNginx04d
```

---

## [명령 3] [server1] settings.py 수정 (10.2.2)

```bash
ls
cd myDjango04/myapp/myapp/
ls
vim settings.py
```

## [파일] [server1] \~/work/ch10/ex01/myDjango04/myapp/myapp/settings.py (DATABASES 부분)

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': 'mysecretpassword',
        'HOST': '10.0.2.4',
        'PORT': '5432',
    }
}
```

- `HOST`: 5장의 `172.17.0.1`(도커 브리지)을 **myserver01 IP `10.0.2.4`** 로 바꾼다.
- `PORT`: PostgreSQL 기본 포트 5432.

## [명령 4] [server1] django 이미지 빌드

```bash
cd ../..
ls
docker image build . -t mydjango_ch10:0.2
docker image ls
```

**▼ 출력값**
```text
REPOSITORY      TAG   IMAGE ID       CREATED          SIZE
mydjango_ch10   0.2   c2ebb64769b6   20 seconds ago   1.08GB
```

## [단계 1] [윈도우] 도커 허브 저장소 만들기
- `hub.docker.com` → **Create a Repository**.
- Repository Name: `mydjango_ch10`, Visibility: **Public** → **Create**.

## [명령 5] [server1] 도커 허브 로그인

```bash
docker login
```

- `Username`: 도커 허브 ID, `Password`: 도커 허브 비밀번호(입력해도 화면에 안 보인다).
- `WARNING! Your password will be stored unencrypted`는 경고일 뿐이다.

**▼ 출력값**
```text
Login Succeeded
```

## [명령 6] [server1] 태그 붙여 올리기

```bash
docker tag mydjango_ch10:0.2 {도커 허브 ID}/mydjango_ch10:0.2
docker push {도커 허브 ID}/mydjango_ch10:0.2
```

- `docker tag`: 같은 이미지에 `ID/이름:태그` 형식의 이름을 하나 더 붙인다. 도커 허브는 이 이름을 보고 어느 저장소에 넣을지 정한다.
- 책은 `{도커 허브 ID}` 자리에 `eeveek8s`를 썼다.

**▼ 출력값**
```text
The push refers to repository [docker.io/{도커 허브 ID}/mydjango_ch10]
5f70bf18a086: Pushed
0.2: digest: sha256:f313a80d... size: 3051
```

## [단계 2] [윈도우] 업로드 확인
- 도커 허브의 `mydjango_ch10` 저장소 → Tags에 `0.2`가 보이면 성공.

---

## [명령 7] [server1] Nginx 설정 수정 (10.2.3)

```bash
cd ~/work/ch10/ex01/
ls
cd myNginx04d/
ls
vim default.conf
```

## [파일] [server1] \~/work/ch10/ex01/myNginx04d/default.conf

```nginx
server{
    listen 80;
    server_name localhost;

    location /{
        proxy_pass http://127.0.0.1:8000;
    }
}
```

- 5장의 `upstream myweb { server djangotest:8000; }` 블록을 지운다.
- `proxy_pass`를 `http://127.0.0.1:8000`(같은 파드의 django)으로 바꾼다.

## [명령 8] [server1] Nginx 이미지 빌드와 업로드

```bash
docker image build . -t mynginxd_ch10:0.3
docker image ls
```

## [단계 3] [윈도우] 도커 허브 저장소 만들기
- Repository Name: `mynginxd_ch10`, **Public** → **Create**.

```bash
docker tag mynginxd_ch10:0.3 {도커 허브 ID}/mynginxd_ch10:0.3
docker push {도커 허브 ID}/mynginxd_ch10:0.3
```

**▼ 출력값**
```text
REPOSITORY      TAG   IMAGE ID       CREATED          SIZE
mynginxd_ch10   0.3   51a3e6f0ca43   20 seconds ago   187MB
mydjango_ch10   0.2   c2ebb64769b6   20 minutes ago   1.08GB
```

---

## [명령 9] [server1] 디플로이먼트 파일 (10.2.4)

```bash
cd ~/work/ch10/ex01/
ls
vim django-deploy.yml
```

## [파일] [server1] \~/work/ch10/ex01/django-deploy.yml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy-django
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: web-deploy
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web-deploy
    spec:
      containers:
      - name: nginx-d
        image: eeveek8s/mynginxd_ch10:0.3
        ports:
        - containerPort: 80

      - name: django-web
        image: eeveek8s/mydjango_ch10:0.2
        ports:
        - containerPort: 8000
```

- `containers`에 두 개를 넣는다: `nginx-d`(80번), `django-web`(8000번).
- `image`의 `eeveek8s`는 **내 도커 허브 ID**로 바꿔 쓴다(책 저자의 공개 이미지를 그대로 써도 동작은 한다).

## [명령 10] [server1] 디플로이먼트 실행

```bash
kubectl apply -f django-deploy.yml
kubectl get pods
```

- 이미지를 도커 허브에서 받느라 `Running`까지 시간이 걸린다. `READY`가 `2/2`(컨테이너 2개)면 정상.

**▼ 출력값**
```text
NAME                            READY   STATUS    RESTARTS   AGE
deploy-django-6dfd744bc7-dj24c  2/2     Running   0          104s
```

---

## [파일] [server1] \~/work/ch10/ex01/django-service.yml (10.2.5)

```bash
vim django-service.yml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: django-service
spec:
  selector:
    app.kubernetes.io/name: web-deploy
  type: ClusterIP
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

- `selector: web-deploy`로 django 파드를 고른다. 파드 안 nginx-d(80)로 보낸다.

## [명령 11] [server1] 서비스 실행

```bash
kubectl apply -f django-service.yml
kubectl get pod,svc
```

---

## [파일] [server1] \~/work/ch10/ex01/django-ingress.yml (10.2.6)

```bash
vim django-ingress.yml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: django-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /test01(/|$)(.*)
        pathType: Prefix
        backend:
          service:
            name: django-service
            port:
              number: 80
```

- `path: /test01(/|$)(.*)`: `/test01`, `/test01/`, `/test01/abc` 모두 잡는다. 괄호는 정규식 그룹이다.
- `rewrite-target: /$2`: 두 번째 그룹(`(.*)`, 즉 `/test01` 뒤의 나머지)만 django에 넘긴다. `/test01/admin` → `/admin`.

## [명령 12] [server1] 인그레스 실행

```bash
kubectl apply -f django-ingress.yml
kubectl get pod,svc,ingress
```

**▼ 출력값**
```text
NAME                                       CLASS   HOSTS   ADDRESS   PORTS   AGE
ingress.networking.k8s.io/django-ingress   nginx   *                 80      21s
```

## [단계 4] [윈도우] 브라우저 확인
- `127.0.0.1:2000/test01` → django 로켓 화면(`The install worked successfully!`).

---

## [명령 13] [server1] 파드 안 확인 (nginx-d)

```bash
kubectl exec -it pod/{deploy-django 파드 이름} -- /bin/bash
cd /etc/nginx/conf.d/
ls
cat default.conf
exit
```

- `-c` 없이 들어가면 첫 번째 컨테이너(`nginx-d`)로 들어간다(`Defaulted container "nginx-d"` 문구).

## [명령 14] [server1] 파드 안 확인 (django-web)

```bash
kubectl exec -it pod/{deploy-django 파드 이름} -c django-web -- /bin/bash
ls
python manage.py inspectdb
exit
```

- `-c django-web`: 컨테이너를 골라서 들어간다.
- `inspectdb`: DB에 접속해서 테이블 구조를 읽는다. 오류 없이 `from django.db import models`까지 나오면 PostgreSQL 연결 성공.

**▼ 출력값**
```text
root@deploy-django-6dfd744bc7-dj24c:/usr/src/app/myapp# python manage.py inspectdb
# This is an auto-generated Django model module.
...
from django.db import models
```

## [명령 15] [server1] 정리

```bash
kubectl delete -f django-ingress.yml
kubectl delete -f django-service.yml
kubectl delete -f django-deploy.yml
kubectl get pods,svc,ingress
```

---
다음: [03-flask.md](03-flask.md)
