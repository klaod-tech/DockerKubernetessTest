# 03. 서비스 (교재 9.3)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch09/ex05~ex08`

## 핵심 개념
| 타입 | 접속 범위 | 이 문서 |
|---|---|---|
| ClusterIP | 클러스터 **안**에서만 고정 IP로 접속 | ex05 |
| NodePort | 모든 노드의 같은 포트(30000\~32767)로 **밖**에서 접속 | ex06 |
| LoadBalancer | 외부 IP 하나로 접속 | ex07 |
| ExternalName | 클러스터 안 이름을 바깥 도메인으로 연결 | ex08 |
- 서비스는 `selector`의 라벨과 같은 라벨을 가진 파드에게 요청을 나눠 준다.

---

## [명령 1] [server1] ex05 폴더

```bash
cd ~/work/ch09
mkdir ex05
cd ex05
cp ../ex02/deploy-test01.yml .
cp ../ex01/nginx-test01.yml .
```

- 앞에서 만든 디플로이먼트(파드 3개)와 테스트용 파드 파일을 그대로 가져온다.

## [파일] [server1] \~/work/ch09/ex05/service-test01.yml

```bash
vim service-test01.yml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app.kubernetes.io/name: web-deploy
  type: ClusterIP
  ports:
  - protocol: TCP
    port: 80
```

- `selector`: `web-deploy` 라벨이 붙은 파드(= deploy-test01의 파드)로 보낸다.
- `type: ClusterIP`: 클러스터 내부 전용 IP를 받는다.
- `port: 80`: 서비스가 받는 포트.

## [명령 2] [server1] ClusterIP 확인

```bash
kubectl apply -f deploy-test01.yml
kubectl apply -f service-test01.yml
kubectl apply -f nginx-test01.yml
kubectl get all
```

- 출력의 `service/web-service` 줄에서 `CLUSTER-IP`를 메모한다.

**▼ 출력값**
```text
NAME                  TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/web-service   ClusterIP   10.105.120.33   <none>        80/TCP    10s
```

## [명령 3] [server1] 파드 안에서 서비스로 접속

```bash
kubectl exec -it nginx01 -- /bin/bash
curl {CLUSTER-IP}:80
exit
```

- `kubectl exec -it 파드 -- /bin/bash`: 파드 안 셸로 들어간다. 프롬프트가 `root@nginx01:/#`로 바뀐다.
- `curl`: 클러스터 안이라서 서비스 IP로 nginx 화면(HTML)이 받아진다.

**▼ 출력값**
```text
<title>Welcome to nginx!</title>
```

## [명령 4] [server1] 정리

```bash
kubectl delete -f service-test01.yml
kubectl delete -f nginx-test01.yml
kubectl get all
```

- 디플로이먼트는 ex06에서 다시 쓰므로 남겨 둔다(지웠다면 ex06에서 다시 apply).

---

## [명령 5] [server1] ex06 폴더 (NodePort)

```bash
cd ~/work/ch09
mkdir ex06
cd ex06
cp ../ex02/deploy-test01.yml .
```

## [파일] [server1] \~/work/ch09/ex06/service-test02.yml

```bash
vim service-test02.yml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service-nodeport
spec:
  selector:
    app.kubernetes.io/name: web-deploy
  type: NodePort
  ports:
  - protocol: TCP
    nodePort: 31001
    port: 80
    targetPort: 80
```

- `nodePort: 31001`: 모든 노드의 31001번 포트로 들어온 요청을 이 서비스로 보낸다.
- `targetPort: 80`: 파드(nginx)가 실제로 듣는 포트.

## [명령 6] [server1] NodePort 실행

```bash
kubectl apply -f deploy-test01.yml
kubectl apply -f service-test02.yml
kubectl get all
```

**▼ 출력값**
```text
service/web-service-nodeport   NodePort   10.98.17.4   <none>   80:31001/TCP   5s
```

## [단계 1] [윈도우] VirtualBox 포트 포워딩 추가
도구 → NAT Networks → `NatNetwork` → 포트 포워딩 → `+`

| 이름 | 프로토콜 | 호스트 IP | 호스트 포트 | 게스트 IP | 게스트 포트 |
|---|---|---|---|---|---|
| Rule 5 | TCP | | 31051 | 10.0.2.5 | 31001 |
| Rule 6 | TCP | | 31061 | 10.0.2.6 | 31001 |

- 이름은 아무거나 괜찮다. **적용**을 누른다.

## [단계 2] [윈도우] 브라우저 확인
- `127.0.0.1:31051`, `127.0.0.1:31061` 둘 다 nginx 화면이 나오면 성공이다.

## [명령 7] [server1] 정리

```bash
kubectl delete -f service-test02.yml
```

---

## [명령 8] [server1] ex07 폴더 (LoadBalancer)

```bash
cd ~/work/ch09
mkdir ex07
cd ex07
cp ../ex02/deploy-test01.yml .
```

## [파일] [server1] \~/work/ch09/ex07/service-test03.yml

```bash
vim service-test03.yml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service-loadbalancer
spec:
  selector:
    app.kubernetes.io/name: web-deploy
  type: LoadBalancer
  ports:
  - protocol: TCP
    nodePort: 31002
    port: 80
    targetPort: 80
  externalIPs:
  - 10.0.2.4
```

- `type: LoadBalancer`: 외부 IP로 접속받는 타입. 아직 MetalLB가 없어서 `externalIPs`로 마스터 노드 IP(10.0.2.4)를 직접 지정한다.
- 1장에서 만든 포트 포워딩(호스트 80 → 10.0.2.4:80)으로 브라우저에서 들어갈 수 있다.

## [명령 9] [server1] 실행

```bash
kubectl apply -f deploy-test01.yml
kubectl apply -f service-test03.yml
kubectl get all
```

**▼ 출력값**
```text
service/web-service-loadbalancer   LoadBalancer   10.110.4.7   10.0.2.4   80:31002/TCP   5s
```

## [단계 3] [윈도우] 브라우저 확인
- `127.0.0.1:80`에 nginx 화면이 나오면 성공이다.

## [명령 10] [server1] 정리

```bash
kubectl delete -f service-test03.yml
kubectl delete -f deploy-test01.yml
```

---

## [명령 11] [server1] ex08 폴더 (ExternalName)

```bash
cd ~/work/ch09
mkdir ex08
cd ex08
cp ../ex01/nginx-test01.yml .
```

## [파일] [server1] \~/work/ch09/ex08/service-test04.yml

```bash
vim service-test04.yml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service-externalname
spec:
  type: ExternalName
  externalName: www.google.com
```

- `type: ExternalName`: 클러스터 안에서 `web-service-externalname`이라는 이름을 부르면 `www.google.com`으로 연결해 준다(DNS 별명).

## [명령 12] [server1] 실행과 확인

```bash
kubectl apply -f service-test04.yml
kubectl apply -f nginx-test01.yml
kubectl get all
kubectl exec -it nginx01 -- /bin/bash
curl web-service-externalname
curl web-service-externalname.default.svc.cluster.local
cat /etc/resolv.conf
exit
```

- 두 curl 모두 구글에서 오는 응답(HTML 또는 `404` 페이지)이 나오면 이름 연결은 된 것이다.
- 긴 이름은 `서비스이름.네임스페이스.svc.cluster.local` 형식이다.
- `/etc/resolv.conf`: 파드가 쓰는 DNS 서버(coreDNS)와 검색 도메인을 보여 준다.

**▼ 출력값**
```text
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
```

## [명령 13] [server1] 정리

```bash
kubectl delete -f service-test04.yml
kubectl delete -f nginx-test01.yml
```

## [명령 14] [server1] (NOTE) 이름 연결이 안 될 때 coreDNS 점검

```bash
kubectl get pods --namespace kube-system | grep coredns
kubectl get svc --namespace=kube-system
kubectl logs -n kube-system -l k8s-app=kube-dns
kubectl delete pod {coredns 파드 이름} --namespace kube-system
```

- coreDNS 파드를 지우면 디플로이먼트가 새로 띄운다. 두 개 모두 지운 뒤 다시 [명령 12]를 해 본다.

---
다음: [04-volume.md](04-volume.md)
