# 02. 디플로이먼트 (교재 9.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch09/ex02~ex04`

## 핵심 개념
- 디플로이먼트 → 레플리카셋 → 파드 순서로 만들어진다. 레플리카셋이 "파드 N개 유지"를 맡는다.
- 파드를 하나 지워도 레플리카셋이 곧바로 새 파드를 만든다.
- 이미지 버전을 바꿔 다시 apply하면 파드가 차례로 교체된다(롤아웃). 되돌리기는 `rollout undo`.

---

## [명령 1] [server1] 명령어로 디플로이먼트 만들기

```bash
kubectl create deployment deploy-hello --image=hello-world
kubectl get pod
kubectl get replicaset
kubectl get deployment
kubectl get deploy,rs,po
kubectl delete deployment deploy-hello
```

- `deploy,rs,po`: deployment, replicaset, pod의 줄임말. 쉼표로 한 번에 본다.

## [명령 2] [server1] 파드 3개짜리 nginx 디플로이먼트

```bash
kubectl create deployment deploy-nginx --image=nginx --replicas=3
kubectl get deploy,rs,po -o wide
kubectl delete pod {파드 이름 하나}
kubectl get deploy,rs,po
kubectl delete deployment deploy-nginx
```

- `{파드 이름 하나}`: 바로 위 출력에서 `pod/deploy-nginx-...` 중 하나를 `pod/` 없이 넣는다.
- 지운 뒤 다시 보면 이름이 다른 새 파드가 생겨 3개가 유지된다.

**▼ 출력값**
```text
NAME                               READY   STATUS              RESTARTS   AGE
pod/deploy-nginx-7c5ddbdf54-2xk9p  1/1     Running             0          2m
pod/deploy-nginx-7c5ddbdf54-8hq4z  1/1     Running             0          2m
pod/deploy-nginx-7c5ddbdf54-tm7rv  0/1     ContainerCreating   0          2s
```

---

## [명령 3] [server1] ex02 폴더

```bash
cd ~/work/ch09
mkdir ex02
cd ex02
```

## [파일] [server1] \~/work/ch09/ex02/deploy-test01.yml

```bash
vim deploy-test01.yml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy-test01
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
      - name: nginx
        image: nginx:latest
```

- `apiVersion: apps/v1`, `kind: Deployment`: 디플로이먼트를 만든다.
- `replicas: 3`: 파드 3개 유지.
- `selector.matchLabels`: 이 라벨이 붙은 파드를 관리 대상으로 삼는다.
- `template`: 만들 파드의 설계도. 여기 `labels`가 위 `matchLabels`와 **같아야** 한다.

## [명령 4] [server1] 실행과 삭제

```bash
kubectl apply -f deploy-test01.yml
kubectl get deploy,rs,po
kubectl delete -f deploy-test01.yml
```

---

## [명령 5] [server1] ex03 폴더 (스케일)

```bash
cd ~/work/ch09
cp -r ex02 ex03
cd ex03
```

## [파일] [server1] \~/work/ch09/ex03/deploy-test02.yml

```bash
vim deploy-test02.yml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy-test01
spec:
  replicas: 5
  selector:
    matchLabels:
      app.kubernetes.io/name: web-deploy
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web-deploy
    spec:
      containers:
      - name: nginx
        image: nginx:latest
```

- deploy-test01과 같고 `replicas`만 **5**이다. 이름(`deploy-test01`)이 같아서 같은 디플로이먼트를 고친 것으로 처리된다.

## [명령 6] [server1] 3개 → 5개로 늘리기

```bash
kubectl apply -f deploy-test01.yml
kubectl get pod
kubectl apply -f deploy-test02.yml
kubectl get pod
kubectl delete -f deploy-test02.yml
```

**▼ 출력값**
```text
deployment.apps/deploy-test01 configured
NAME                             READY   STATUS    RESTARTS   AGE
deploy-test01-6bd9d8bb8b-4k2zt   1/1     Running   0          1m
...(5줄)
```

---

## [명령 7] [server1] ex04 폴더 (롤아웃)

```bash
cd ~/work/ch09
mkdir ex04
cd ex04
```

## [파일] [server1] \~/work/ch09/ex04/deploy-test03.yml

```bash
vim deploy-test03.yml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy-test01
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
      - name: nginx
        image: nginx:1.24
```

## [파일] [server1] \~/work/ch09/ex04/deploy-test04.yml

```bash
cp deploy-test03.yml deploy-test04.yml
vim deploy-test04.yml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy-test01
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
      - name: nginx
        image: nginx:1.25
```

- 두 파일은 이미지 버전(1.24 / 1.25)만 다르다.

## [명령 8] [server1] 버전 바꾸기와 되돌리기

```bash
diff deploy-test03.yml deploy-test04.yml
kubectl apply -f deploy-test03.yml
kubectl describe deployment deploy-test01
kubectl apply -f deploy-test04.yml
kubectl describe deployment deploy-test01
kubectl rollout undo deployment deploy-test01
kubectl describe deployment deploy-test01
kubectl delete -f deploy-test03.yml
```

- `diff`: 두 파일에서 다른 줄만 보여 준다.
- `describe`의 `Image:` 줄을 보면 1.24 → 1.25 → (undo 후) 1.24로 바뀐다.

**▼ 출력값**
```text
<     image: nginx:1.24
---
>     image: nginx:1.25
    Image:        nginx:1.25
deployment.apps/deploy-test01 rolled back
    Image:        nginx:1.24
```

---
다음: [03-service.md](03-service.md)
