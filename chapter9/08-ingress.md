# 08. 인그레스로 서비스 배포 (교재 9.6.6\~9.6.7)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch09/ex13`, `work/ch09/ex14`

## 핵심 개념
- 흐름: 브라우저 `127.0.0.1:2000/test01` → (포트 포워딩) → 인그레스 컨트롤러 `10.0.2.20:80` → 인그레스 규칙 `/test01` → 서비스 → 파드.
- 세 파일의 연결 고리: 인그레스의 `service.name` = 서비스의 `metadata.name`, 서비스의 `selector` = 디플로이먼트의 파드 라벨.
- `rewrite-target: /`: 브라우저는 `/test01`로 들어오지만 파드(nginx)에는 `/`로 바꿔서 전달한다.

---

## [명령 1] [server1] ex13 폴더

```bash
cd ~/work/ch09/
ls
mkdir ex13
ls
cd ex13
```

## [파일] [server1] \~/work/ch09/ex13/ingress01-deploy.yml

```bash
vim ingress01-deploy.yml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ingress-deploy-test01
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: web-deploy01
  template:
    metadata:
      labels:
         app.kubernetes.io/name: web-deploy01
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
```

- 파드 3개, 라벨 `web-deploy01`, 이미지 nginx:1.25.

## [파일] [server1] \~/work/ch09/ex13/ingress01-service.yml

```bash
vim ingress01-service.yml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ingress-service-test01
spec:
  selector:
    app.kubernetes.io/name: web-deploy01
  type: ClusterIP
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

- `selector`가 디플로이먼트 라벨(`web-deploy01`)과 같다. 밖에서는 인그레스로 들어오므로 ClusterIP면 충분하다.

## [파일] [server1] \~/work/ch09/ex13/ingress01-ingress.yml

```bash
vim ingress01-ingress.yml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-test01
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /test01
        pathType: Prefix
        backend:
          service:
            name: ingress-service-test01
            port:
              number: 80
```

- `apiVersion: networking.k8s.io/v1`, `kind: Ingress`.
- `ingressClassName: nginx`: 어떤 인그레스 컨트롤러가 처리할지. `kubectl get ingressclass`에 나오는 이름과 같아야 한다.
- `path: /test01`, `pathType: Prefix`: `/test01`로 시작하는 주소를 이 규칙으로 보낸다(`Exact`는 정확히 같을 때만).
- `backend.service`: 보낼 서비스 이름과 포트.
- 참고: 하위 경로(`/test01/abc`)까지 넘기려면 `rewrite-target: /$2`, `path: /test01(/|$)(.*)`로 쓴다. 10장에서 이 방식을 쓴다.

## [명령 2] [server1] 순서대로 실행

```bash
kubectl apply -f ingress01-deploy.yml
kubectl get all
kubectl apply -f ingress01-service.yml
kubectl get service
kubectl apply -f ingress01-ingress.yml
kubectl get ingress
```

- 인그레스 `ADDRESS`는 처음엔 비어 있고 1분쯤 지나야 채워진다.
- 브라우저로는 `ADDRESS`가 아니라 **인그레스 컨트롤러의 EXTERNAL-IP(10.0.2.20)** 로 들어간다(`kubectl get all --namespace mynginx`로 확인).

**▼ 출력값**
```text
NAME             CLASS   HOSTS   ADDRESS    PORTS   AGE
ingress-test01   nginx   *       10.0.2.6   80      72s
```

## [단계 1] [윈도우] 브라우저 확인
- `127.0.0.1:2000/test01` → `Welcome to nginx!`

## [명령 3] [server1] 정리

```bash
kubectl delete -f ingress01-ingress.yml
kubectl delete -f ingress01-service.yml
kubectl delete -f ingress01-deploy.yml
kubectl get ingress
```

---

## [명령 4] [server1] ex14 폴더 (서비스 2개)

```bash
cd ~/work/ch09/
ls
cp -r ex13 ex14
ls
cd ex14/
ls
```

## [파일] [server1] \~/work/ch09/ex14/ingress02-deploy.yml

```bash
vim ingress02-deploy.yml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ingress-deploy-test02
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: web-deploy02
  template:
    metadata:
      labels:
         app.kubernetes.io/name: web-deploy02
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
```

- 이름 `ingress-deploy-test02`, 라벨 `web-deploy02`만 01과 다르다.

## [파일] [server1] \~/work/ch09/ex14/ingress02-service.yml

```bash
vim ingress02-service.yml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ingress-service-test02
spec:
  selector:
    app.kubernetes.io/name: web-deploy02
  type: ClusterIP
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

## [파일] [server1] \~/work/ch09/ex14/ingress02-ingress.yml

```bash
vim ingress02-ingress.yml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-test02
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /test01
        pathType: Prefix
        backend:
          service:
            name: ingress-service-test01
            port:
              number: 80
      - path: /test02
        pathType: Prefix
        backend:
          service:
            name: ingress-service-test02
            port:
              number: 80
```

- `paths`에 두 번째 경로 `/test02` → `ingress-service-test02`를 추가했다.

## [명령 5] [server1] 실행

```bash
kubectl apply -f ingress01-deploy.yml
kubectl apply -f ingress01-service.yml
kubectl apply -f ingress02-deploy.yml
kubectl apply -f ingress02-service.yml
kubectl get all
kubectl apply -f ingress02-ingress.yml
kubectl get ingress
```

**▼ 출력값**
```text
service/ingress-service-test01   ClusterIP   10.110.161.51   <none>   80/TCP
service/ingress-service-test02   ClusterIP   10.98.179.163   <none>   80/TCP
NAME             CLASS   HOSTS   ADDRESS    PORTS   AGE
ingress-test02   nginx   *       10.0.2.6   80      3m30s
```

## [단계 2] [윈도우] 브라우저 확인
- `127.0.0.1:2000/test01`, `127.0.0.1:2000/test02` 둘 다 `Welcome to nginx!`

## [명령 6] [server1] 정리

```bash
kubectl delete -f ingress02-ingress.yml
kubectl delete -f ingress01-service.yml
kubectl delete -f ingress02-service.yml
kubectl delete -f ingress01-deploy.yml
kubectl delete -f ingress02-deploy.yml
kubectl get ingress
kubectl get all
```

---
다음: [09-job-cronjob.md](09-job-cronjob.md)
