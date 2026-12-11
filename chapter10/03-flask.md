# 03. 인그레스를 활용한 Flask 실행 (교재 10.3)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch10/ex02`

## 핵심 개념
- 02(django)와 같은 구조이다. 다른 점은 앱 포트(**8001**), 컨테이너 이름(`nginx-f`, `flask-web`), 라벨(`flask-web-deploy`), 경로(`/test02`).
- 6장 Nginx는 81번을 들었지만, 여기서는 파드마다 IP가 따로라서 **80번**으로 바꾼다.

---

## [명령 1] [server1] ex02 폴더 만들기

```bash
cd work/ch10/
ls
mkdir ex02
ls
cd ex02
pwd
```

## [명령 2] [server1] 6장 폴더 복사

```bash
cd
cd work/ch06/ex02/
ls
cp -r ./ /home/eevee/work/ch10/ex02
cd
cd work/ch10/ex02/
ls
```

**▼ 출력값**
```text
myFlask02  myNginx02f
```

---

## [명령 3] [server1] Flask 파일 확인 (10.3.2)

```bash
cd myFlask02/
ls
cd myapp/
ls
cat main.py
cd ..
ls
cat Dockerfile
cat requirements.txt
ls
```

- 세 파일 모두 6장 그대로 쓴다. 수정할 곳이 없다.

## [파일] [server1] \~/work/ch10/ex02/myFlask02/Dockerfile (확인만)

```dockerfile
FROM python:3.11.6

WORKDIR /usr/src/app

COPY . .

RUN python -m pip install --upgrade pip
RUN pip install -r requirements.txt

WORKDIR ./myapp

CMD gunicorn --bind 0.0.0.0:8001 main:app

EXPOSE 8001
```

## [파일] [server1] \~/work/ch10/ex02/myFlask02/requirements.txt (확인만)

```text
flask==3.0.0
gunicorn==20.1.0
```

## [명령 4] [server1] Flask 이미지 빌드

```bash
docker image build . -t myflask_ch10:0.2
docker image ls
```

## [단계 1] [윈도우] 도커 허브 저장소 만들기
- `hub.docker.com` → Repositories → **Create repository**.
- Repository Name: `myflask_ch10`, **Public** → **Create**.

## [명령 5] [server1] 로그인과 업로드

```bash
docker login
docker tag myflask_ch10:0.2 {도커 허브 ID}/myflask_ch10:0.2
docker push {도커 허브 ID}/myflask_ch10:0.2
```

- 02에서 이미 로그인했다면 `docker login`은 바로 `Login Succeeded`가 나온다.

---

## [명령 6] [server1] Nginx 설정 수정 (10.3.3)

```bash
cd ~/work/ch10/ex02/
ls
cd myNginx02f/
ls
vim default.conf
```

## [파일] [server1] \~/work/ch10/ex02/myNginx02f/default.conf

```nginx
server{
    listen 80;
    server_name localhost;

    location /{
        proxy_pass http://127.0.0.1:8001;
    }
}
```

- `listen 81` → **80**.
- `upstream` 블록을 지우고 `proxy_pass http://127.0.0.1:8001`(같은 파드의 Flask)로 바꾼다.

## [명령 7] [server1] Nginx 이미지 빌드와 업로드

```bash
docker image build . -t mynginxf_ch10:0.3
docker image ls
```

## [단계 2] [윈도우] 도커 허브 저장소 만들기
- Repository Name: `mynginxf_ch10`, **Public** → **Create**.

```bash
docker tag mynginxf_ch10:0.3 {도커 허브 ID}/mynginxf_ch10:0.3
docker push {도커 허브 ID}/mynginxf_ch10:0.3
```

**▼ 출력값**
```text
REPOSITORY      TAG   IMAGE ID       CREATED          SIZE
mynginxf_ch10   0.3   0774cf764136   17 seconds ago   187MB
myflask_ch10    0.2   931efe2c7e2b   10 days ago      1.04GB
```

---

## [파일] [server1] \~/work/ch10/ex02/flask-deploy.yml (10.3.4)

```bash
cd ~/work/ch10/ex02/
vim flask-deploy.yml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy-flask
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: flask-web-deploy
  template:
    metadata:
      labels:
        app.kubernetes.io/name: flask-web-deploy
    spec:
      containers:
      - name: nginx-f
        image: eeveek8s/mynginxf_ch10:0.3
        ports:
        - containerPort: 80

      - name: flask-web
        image: eeveek8s/myflask_ch10:0.2
        ports:
        - containerPort: 8001
```

- 컨테이너 `nginx-f`(80) + `flask-web`(8001). `eeveek8s`는 내 도커 허브 ID로 바꿔 쓴다.

## [명령 8] [server1] 디플로이먼트 실행

```bash
ls
kubectl apply -f flask-deploy.yml
kubectl get all
```

## [파일] [server1] \~/work/ch10/ex02/flask-service.yml (10.3.5)

```bash
vim flask-service.yml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: flask-service
spec:
  selector:
    app.kubernetes.io/name: flask-web-deploy
  type: ClusterIP
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

## [명령 9] [server1] 서비스 실행

```bash
ls
kubectl apply -f flask-service.yml
kubectl get all
```

## [파일] [server1] \~/work/ch10/ex02/flask-ingress.yml (10.3.6)

```bash
vim flask-ingress.yml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: flask-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /test02(/|$)(.*)
        pathType: Prefix
        backend:
          service:
            name: flask-service
            port:
              number: 80
```

- 경로가 `/test02`이고 `flask-service`로 보낸다. 나머지는 django 인그레스와 같다.

## [명령 10] [server1] 인그레스 실행

```bash
ls
kubectl apply -f flask-ingress.yml
kubectl get ingress
```

**▼ 출력값**
```text
NAME            CLASS   HOSTS   ADDRESS    PORTS   AGE
flask-ingress   nginx   *       10.0.2.6   80      19s
```

## [단계 3] [윈도우] 브라우저 확인
- `127.0.0.1:2000/test02` → `hello world!`

## [명령 11] [server1] 정리

```bash
kubectl delete -f flask-ingress.yml
kubectl delete -f flask-service.yml
kubectl delete -f flask-deploy.yml
kubectl get pod,svc,ingress
```

---
다음: [04-django-flask.md](04-django-flask.md)
