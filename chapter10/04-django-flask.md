# 04. 인그레스를 활용한 django와 Flask 실행 (교재 10.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch10/ex03`

## 핵심 개념
- 디플로이먼트·서비스 파일은 02·03의 것을 그대로 복사한다. **인그레스 파일 하나**에 경로 두 개를 넣는다.
- `/test01` → `django-service`, `/test02` → `flask-service`.
- django와 Flask 디플로이먼트는 라벨(`web-deploy`, `flask-web-deploy`)이 달라서 서비스가 섞이지 않는다.

---

## [명령 1] [server1] ex03 폴더 만들기 (10.4.1)

```bash
cd work/ch10/
ls
mkdir ex03
cd ex03/
pwd
```

## [명령 2] [server1] django 파일 복사

```bash
cd ..
ls
cd ex01/
ls
cp django-deploy.yml django-service.yml ../ex03
cd ..
cd ex03/
ls
```

## [명령 3] [server1] Flask 파일 복사

```bash
cd ..
ls
cd ex02
ls
cp flask-deploy.yml flask-service.yml ../ex03
cd ..
cd ex03
ls
```

**▼ 출력값**
```text
django-deploy.yml  django-service.yml  flask-deploy.yml  flask-service.yml
```

## [파일] [server1] \~/work/ch10/ex03/django-flask-ingress.yml

```bash
vim django-flask-ingress.yml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: django-flask-ingress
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

      - path: /test02(/|$)(.*)
        pathType: Prefix
        backend:
          service:
            name: flask-service
            port:
              number: 80
```

- `paths` 아래 두 경로: `/test01(/|$)(.*)` → django-service, `/test02(/|$)(.*)` → flask-service.

---

## [명령 4] [server1] 디플로이먼트 실행 (10.4.2)

```bash
ls
kubectl apply -f django-deploy.yml
kubectl apply -f flask-deploy.yml
kubectl get all
```

## [명령 5] [server1] 서비스 실행

```bash
kubectl apply -f django-service.yml
kubectl apply -f flask-service.yml
kubectl get svc
```

**▼ 출력값**
```text
NAME             TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
django-service   ClusterIP   10.104.46.224   <none>        80/TCP    11s
flask-service    ClusterIP   10.99.64.86     <none>        80/TCP    5s
kubernetes       ClusterIP   10.96.0.1       <none>        443/TCP   2d10h
```

## [명령 6] [server1] 인그레스 실행

```bash
kubectl apply -f django-flask-ingress.yml
kubectl get all
kubectl get ingress
```

## [단계 1] [윈도우] 브라우저 확인
- `127.0.0.1:2000/test01` → django 로켓 화면
- `127.0.0.1:2000/test02` → `hello world!`

## [명령 7] [server1] 정리

```bash
kubectl delete -f django-flask-ingress.yml
kubectl delete -f django-service.yml
kubectl delete -f flask-service.yml
kubectl delete -f django-deploy.yml
kubectl delete -f flask-deploy.yml
kubectl get ingress
kubectl get all
```

---
다음: [../chapter11/README.md](../chapter11/README.md)
