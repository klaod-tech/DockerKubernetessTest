# 04. 볼륨 (교재 9.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch09/ex09~ex11`

## 핵심 개념
| 종류 | 데이터 위치 | 파드를 지우면 |
|---|---|---|
| emptyDir | 파드 안 임시 공간 | 같이 사라진다 |
| hostPath | 파드가 도는 **노드**의 폴더 | 노드 폴더에 남는다 |
| PV·PVC | 외부 저장소(이 실습은 myserver03의 NFS) | 저장소에 남는다 |
- PV(PersistentVolume)는 관리자가 준비한 저장 공간, PVC(PersistentVolumeClaim)는 파드가 "이만큼 쓰겠다"고 요청하는 것이다. `storageClassName`이 같은 PV와 PVC가 연결된다.

---

## [명령 1] [server1] ex09 폴더 (emptyDir)

```bash
cd ~/work/ch09
mkdir ex09
cd ex09
```

## [파일] [server1] \~/work/ch09/ex09/volume-test01.yml

```bash
vim volume-test01.yml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-volume-01
spec:
  containers:
  - name: nginx-test01
    image: nginx:latest
    volumeMounts:
    - name: empty-test01
      mountPath: /mount01
  volumes:
  - name: empty-test01
    emptyDir: {}
```

- `volumes.emptyDir: {}`: 빈 임시 볼륨을 만든다.
- `volumeMounts.mountPath: /mount01`: 그 볼륨을 컨테이너의 `/mount01`에 붙인다.

## [명령 2] [server1] 실행과 확인

```bash
kubectl apply -f volume-test01.yml
kubectl get pod
kubectl exec -it nginx-volume-01 -- /bin/bash
ls
cd mount01
echo "test" > ./test.txt
ls
exit
kubectl delete -f volume-test01.yml
```

**▼ 출력값**
```text
bin  boot  dev  docker-entrypoint.d  ...  mount01  ...
test.txt
```

---

## [명령 3] [server3] hostPath용 폴더 만들기

```bash
ssh myserver03
mkdir work/volhost01
ls work
exit
```

- 파드가 myserver03에서 돌 때 쓸 폴더이다. 03의 홈에 `work` 폴더가 없으면 `mkdir -p work/volhost01`.

## [명령 4] [server1] ex10 폴더 (hostPath)

```bash
cd ~/work/ch09
mkdir ex10
cd ex10
kubectl get nodes --show-labels
```

- `--show-labels`: 노드에 붙은 라벨을 본다. `kubernetes.io/hostname=myserver03` 라벨로 파드를 보낼 노드를 고른다.

## [파일] [server1] \~/work/ch09/ex10/volume-test02.yml

```bash
vim volume-test02.yml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-volume-02
spec:
  nodeSelector:
    kubernetes.io/hostname: myserver03
  containers:
  - name: nginx-test01
    image: nginx:latest
    volumeMounts:
    - name: hostpath-test01
      mountPath: /mount01
  volumes:
  - name: hostpath-test01
    hostPath:
      path: /home/eevee/work/volhost01
      type: DirectoryOrCreate
```

- `nodeSelector`: 이 파드를 myserver03에만 띄운다.
- `hostPath.path`: 노드(myserver03)의 실제 폴더 경로.
- `type: DirectoryOrCreate`: 폴더가 없으면 만든다.

## [파일] [server1] \~/work/ch09/ex10/volume-test03.yml

```bash
vim volume-test03.yml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-volume-03
spec:
  nodeSelector:
    kubernetes.io/hostname: myserver02
  containers:
  - name: nginx-test01
    image: nginx:latest
    volumeMounts:
    - name: hostpath-test01
      mountPath: /mount01
  volumes:
  - name: hostpath-test01
    hostPath:
      path: /home/eevee/work/volhost01
      type: DirectoryOrCreate
```

- 같은 경로지만 **myserver02**에 띄운다. hostPath는 노드마다 따로라서 03에서 만든 파일이 02 파드에는 안 보인다.

## [명령 5] [server1] 실행과 확인

```bash
kubectl apply -f volume-test02.yml
kubectl get pod -o wide
kubectl exec -it nginx-volume-02 -- /bin/bash
cd mount01
echo "test" > ./test.txt
ls
exit
kubectl apply -f volume-test03.yml
kubectl exec -it nginx-volume-03 -- /bin/bash
ls mount01
exit
```

- 02 파드에서 만든 `test.txt`가 myserver03의 `~/work/volhost01`에 생긴다(`ssh myserver03` 후 `ls work/volhost01`로 확인 가능).
- 03 파드(myserver02)의 `mount01`은 비어 있다.

## [명령 6] [server1] 정리

```bash
kubectl delete -f volume-test02.yml
kubectl delete -f volume-test03.yml
```

---

## [명령 7] [server1·server2·server3] NFS 프로그램 설치

```bash
sudo apt install nfs-common
```

- 세 노드 모두 설치한다(파드가 어느 노드에서든 NFS를 붙일 수 있어야 한다).

## [명령 8] [server3] NFS 서버 설정

```bash
sudo apt install nfs-kernel-server
sudo mkdir /tmp/k8s-pv
sudo vim /etc/exports
```

## [파일] [server3] /etc/exports (myserver03, 맨 아래에 추가)

```text
/tmp/k8s-pv 10.0.2.5(rw,no_root_squash)
```

- `/tmp/k8s-pv` 폴더를 10.0.2.5(myserver02)에게 읽기·쓰기(`rw`)로 공유한다.
- `no_root_squash`: 접속한 쪽의 root를 여기서도 root로 인정한다.

```bash
sudo systemctl restart nfs-server
sudo systemctl status nfs-server
```

## [명령 9] [server1] ex11 폴더 (PV·PVC)

```bash
cd ~/work/ch09
mkdir ex11
cd ex11
```

## [파일] [server1] \~/work/ch09/ex11/volume-test04-1-pv.yml

```bash
vim volume-test04-1-pv.yml
```

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-01
spec:
  accessModes:
  - ReadWriteOnce
  capacity:
    storage: 100Mi
  persistentVolumeReclaimPolicy: Retain
  storageClassName: pv-test-01
  nfs:
    server: 10.0.2.6
    path: /tmp/k8s-pv
```

- `capacity.storage: 100Mi`: 이 PV의 크기.
- `accessModes: ReadWriteOnce`: 한 노드에서만 읽기·쓰기로 붙일 수 있다.
- `persistentVolumeReclaimPolicy: Retain`: PVC를 지워도 데이터를 남긴다.
- `nfs.server`, `nfs.path`: myserver03의 NFS 공유 폴더.

## [파일] [server1] \~/work/ch09/ex11/volume-test04-2-pvc.yml

```bash
vim volume-test04-2-pvc.yml
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-01
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 30Mi
  storageClassName: pv-test-01
```

- `storage: 30Mi`를 요청한다. `storageClassName`이 PV와 같아서 pv-01에 연결된다.

## [파일] [server1] \~/work/ch09/ex11/volume-test04-3-pod.yml

```bash
vim volume-test04-3-pod.yml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-volume-04
spec:
  nodeSelector:
    kubernetes.io/hostname: myserver02
  containers:
  - name: nginx-test01
    image: nginx:latest
    volumeMounts:
    - name: nfs-pv-01
      mountPath: /mount01
  volumes:
  - name: nfs-pv-01
    persistentVolumeClaim:
      claimName: pvc-01
```

- `claimName: pvc-01`: 위 PVC를 볼륨으로 쓴다. NFS를 10.0.2.5에만 열었으므로 파드를 myserver02로 보낸다.

## [명령 10] [server1] 실행과 확인

```bash
kubectl apply -f volume-test04-1-pv.yml
kubectl get pv
kubectl apply -f volume-test04-2-pvc.yml
kubectl get pv,pvc
kubectl apply -f volume-test04-3-pod.yml
kubectl get pod -o wide
kubectl exec -it nginx-volume-04 -- /bin/bash
cd mount01
echo "test" > ./test.txt
exit
```

**▼ 출력값**
```text
NAME                     CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM            STORAGECLASS
persistentvolume/pv-01   100Mi      RWO            Retain           Bound    default/pvc-01   pv-test-01
NAME                           STATUS   VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/pvc-01   Bound    pv-01    100Mi      RWO            pv-test-01
```

## [명령 11] [server3] NFS 폴더에 파일이 생겼는지 확인

```bash
ls /tmp/k8s-pv
```

**▼ 출력값**
```text
test.txt
```

## [명령 12] [server1] 정리

```bash
kubectl delete -f volume-test04-3-pod.yml
kubectl delete -f volume-test04-2-pvc.yml
kubectl delete -f volume-test04-1-pv.yml
```

---
다음: [05-statefulset.md](05-statefulset.md)
