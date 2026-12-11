# 05. 스테이트풀셋 (교재 9.5)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch09/ex12`

## 핵심 개념
- 디플로이먼트 파드는 이름이 무작위(`...-7c5dd-2xk9p`)지만, 스테이트풀셋 파드는 **순서 번호**가 붙는다(`sfs-test01-0`, `-1`, `-2`). 줄일 때는 큰 번호부터 지운다.
- 헤드리스 서비스(`clusterIP: None`)와 함께 써서 파드마다 고정된 이름으로 찾아갈 수 있다.
- `volumeClaimTemplates`: 파드 하나마다 PVC를 자동으로 하나씩 만든다.

---

## [명령 1] [server1] ex12 폴더

```bash
cd ~/work/ch09
mkdir ex12
cd ex12
cp ../ex01/nginx-test01.yml .
```

## [파일] [server1] \~/work/ch09/ex12/statefulset-service.yml

```bash
vim statefulset-service.yml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: sfs-service01
spec:
  selector:
    app.kubernetes.io/name: web-sfs01
  type: ClusterIP
  clusterIP: None
  ports:
  - protocol: TCP
    port: 80
```

- `clusterIP: None`: 대표 IP를 만들지 않는 헤드리스 서비스.

## [파일] [server1] \~/work/ch09/ex12/statefulset-web01.yml

```bash
vim statefulset-web01.yml
```

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: sfs-test01
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: web-sfs01
  serviceName: sfs-service01
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web-sfs01
    spec:
      containers:
      - name: nginx
        image: nginx:latest
```

- `kind: StatefulSet`, `replicas: 3`.
- `serviceName`: 위 헤드리스 서비스 이름과 같아야 한다.

## [명령 2] [server1] 실행

```bash
kubectl apply -f statefulset-service.yml
kubectl apply -f statefulset-web01.yml
kubectl get all -o wide
```

**▼ 출력값**
```text
NAME               READY   STATUS    RESTARTS   AGE   IP
pod/sfs-test01-0   1/1     Running   0          20s   192.168.131.10
pod/sfs-test01-1   1/1     Running   0          15s   192.168.13.12
pod/sfs-test01-2   1/1     Running   0          10s   192.168.131.11
service/sfs-service01   ClusterIP   None   <none>   80/TCP
```

## [명령 3] [server1] 테스트 파드에서 접속

```bash
kubectl apply -f nginx-test01.yml
kubectl exec -it nginx01 -- /bin/bash
curl {sfs-test01-0 파드 IP}
exit
```

- `{...}`에는 [명령 2] 출력의 파드 IP를 넣는다.

## [파일] [server1] \~/work/ch09/ex12/statefulset-web02.yml

```bash
vim statefulset-web02.yml
```

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: sfs-test01
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: web-sfs01
  serviceName: sfs-service01
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web-sfs01
    spec:
      containers:
      - name: nginx
        image: nginx:latest
```

- `replicas`만 2로 줄였다.

## [명령 4] [server1] 개수 줄이기

```bash
kubectl apply -f statefulset-web02.yml
kubectl get pod
```

- 가장 큰 번호인 `sfs-test01-2`가 지워진다.

## [명령 5] [server1] 정리

```bash
kubectl delete pods --all
kubectl delete services,statefulsets --all
kubectl get all
```

- `--all`: default 네임스페이스의 해당 종류를 모두 지운다. 기본 `kubernetes` 서비스는 자동으로 다시 생긴다.

---

## [파일] [server1] \~/work/ch09/ex12/statefulset-vol01-pv.yml

```bash
vim statefulset-vol01-pv.yml
```

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-sfs01
spec:
  accessModes:
  - ReadWriteOnce
  capacity:
    storage: 100Mi
  persistentVolumeReclaimPolicy: Retain
  storageClassName: pv-sfs-test01
  hostPath:
    path: /home/eevee/work/volhost01
    type: DirectoryOrCreate
```

- 04 문서의 hostPath 폴더(`~/work/volhost01`)를 PV로 쓴다.

## [파일] [server1] \~/work/ch09/ex12/statefulset-vol02.yml

```bash
vim statefulset-vol02.yml
```

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: sfs-test01
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: web-sfs01
  serviceName: sfs-service01
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web-sfs01
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        volumeMounts:
        - name: sfs-vol01
          mountPath: /mount01
  volumeClaimTemplates:
  - metadata:
      name: sfs-vol01
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: pv-sfs-test01
      resources:
        requests:
          storage: 20Mi
```

- `volumeClaimTemplates`: 파드마다 `sfs-vol01-sfs-test01-0` 같은 이름의 PVC(20Mi)를 만든다.

## [명령 6] [server1] 실행

```bash
kubectl apply -f statefulset-vol01-pv.yml
kubectl apply -f statefulset-service.yml
kubectl apply -f statefulset-vol02.yml
kubectl get all,pv,pvc
```

**▼ 출력값**
```text
pod/sfs-test01-0   1/1     Running   0          15s
persistentvolume/pv-sfs01   100Mi   RWO   Retain   Bound   default/sfs-vol01-sfs-test01-0   pv-sfs-test01
persistentvolumeclaim/sfs-vol01-sfs-test01-0   Bound   pv-sfs01   100Mi   RWO   pv-sfs-test01
```

## [파일] [server1] \~/work/ch09/ex12/statefulset-vol03.yml

```bash
vim statefulset-vol03.yml
```

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: sfs-test01
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: web-sfs01
  serviceName: sfs-service01
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web-sfs01
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        volumeMounts:
        - name: sfs-vol01
          mountPath: /mount01
  volumeClaimTemplates:
  - metadata:
      name: sfs-vol01
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: pv-sfs-test01
      resources:
        requests:
          storage: 20Mi
```

- `replicas`만 2로 늘렸다.

## [명령 7] [server1] 파드 2개로 늘리기

```bash
kubectl apply -f statefulset-vol03.yml
kubectl get pod
kubectl describe pvc
```

- 두 번째 파드는 `Pending`에서 멈춘다. PV가 하나뿐이고 이미 첫 번째 PVC에 묶였기 때문이다(책이 의도한 결과).

**▼ 출력값**
```text
sfs-test01-1   0/1     Pending   0          20s
...
Events:
  Normal  FailedBinding  ...  no persistent volumes available for this claim ...
```

## [명령 8] [server1] 정리

```bash
kubectl delete pods --all
kubectl delete services,statefulsets --all
kubectl delete pv,pvc --all
kubectl get all,pv,pvc
```

---
다음: [06-helm-ingress-controller.md](06-helm-ingress-controller.md)
