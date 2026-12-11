# 07. MetalLB로 LoadBalancer 구성 (교재 9.6.5)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/app/metallb/metallb-0.13.12/my-config.yaml`

## 핵심 개념
- 클라우드가 아닌 내 PC(온프레미스)에는 LoadBalancer 타입 서비스에 외부 IP를 나눠 줄 장치가 없다. **MetalLB**가 그 역할을 대신한다.
- 나눠 줄 IP 범위(`10.0.2.20~10.0.2.40`)를 정해 두면, LoadBalancer 서비스가 생길 때마다 그 안에서 IP를 하나씩 준다. 노드 IP(10.0.2.4\~6)와 겹치지 않게 잡는다.
- MetalLB(L2 모드)를 쓰려면 kube-proxy의 `strictARP`를 `true`로 바꿔야 한다.

---

## [명령 1] strictARP 확인과 변경

```bash
kubectl get configmap kube-proxy -n kube-system -o yaml | grep strictARP
kubectl get configmap kube-proxy -n kube-system -o yaml | \
sed -e "s/strictARP: false/strictARP: true/" | \
kubectl apply -f - -n kube-system
kubectl get configmap kube-proxy -n kube-system -o yaml | grep strictARP
```

- 첫 줄: 현재 값(`false`)을 본다.
- 둘째\~넷째 줄: 설정을 꺼내 `false`를 `true`로 바꾼 뒤 다시 적용한다. `\`는 줄 바꿈 이어쓰기.
- `missing the kubectl.kubernetes.io/last-applied-configuration annotation` 경고는 무시해도 된다.

**▼ 출력값**
```text
    strictARP: false
configmap/kube-proxy configured
    strictARP: true
```

## [명령 2] 폴더와 저장소

```bash
cd ~/work/app/
ls
mkdir metallb
ls
cd metallb/
helm repo add metallb https://metallb.github.io/metallb
helm repo update
helm search repo metallb
```

**▼ 출력값**
```text
NAME              CHART VERSION   APP VERSION   DESCRIPTION
bitnami/metallb   4.7.14          0.13.12       MetalLB is a load-balancer implementation ...
metallb/metallb   0.13.12         v0.13.12      A network load-balancer implementation ...
```

- 두 개가 나오는데 `metallb/metallb`를 쓴다.

## [명령 3] 차트 내려받기

```bash
helm pull metallb/metallb --version 0.13.12  # ★ 변경 (책: helm pull metallb/metallb)
ls
tar xvfz metallb-0.13.12.tgz
ls
mv metallb metallb-0.13.12
ls
cd metallb-0.13.12/
ls
cp values.yaml my-values.yaml
ls
```

- `--version 0.13.12`: 책과 같은 차트 버전을 받는다. 빼면 최신 차트가 받아져 파일·폴더 이름과 설정 줄 번호가 책과 달라진다.

## [명령 4] 네임스페이스와 설치

```bash
kubectl create namespace mymetallb
kubectl get namespace
helm install --namespace mymetallb --generate-name metallb/metallb --version 0.13.12 -f my-values.yaml  # ★ 변경 (책: helm install --namespace mymetallb --generate-name metallb/metallb -f my-values.yaml)
```

**▼ 출력값**
```text
NAME: metallb-1699835903
NAMESPACE: mymetallb
STATUS: deployed
MetalLB is now running in the cluster.
```

## [명령 5] 설치 확인

```bash
kubectl get all --namespace mymetallb
kubectl get configmap --namespace mymetallb
```

- `controller` 1개와 노드마다 `speaker` 1개(총 3개)가 `Running`이면 정상이다.
- `metallb-webhook-service`의 EXTERNAL-IP가 `<none>`인 것은 정상이다(클러스터 안에서만 쓰는 서비스).

**▼ 출력값**
```text
pod/metallb-1699835903-controller-6cc66f646d-jpkgf   1/1   Running   0   1m
pod/metallb-1699835903-speaker-2jmnc                 4/4   Running   0   1m
pod/metallb-1699835903-speaker-4rxfg                 4/4   Running   0   1m
pod/metallb-1699835903-speaker-ln9rp                 4/4   Running   0   1m
```

---

## [명령 6] IP 범위 설정 파일 만들기

```bash
cd ~/work/app/metallb/metallb-0.13.12/
ls
vim my-config.yaml
```

## [파일] \~/work/app/metallb/metallb-0.13.12/my-config.yaml

```yaml
---
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: my-metallb-config
  namespace: mymetallb
spec:
  addresses:
  - 10.0.2.20-10.0.2.40
  autoAssign: true
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: my-metallb-config
  namespace: mymetallb
spec:
  ipAddressPools:
    - my-metallb-config
```

- `---`: 한 파일에 YAML 문서 두 개를 넣을 때 구분선.
- `IPAddressPool`: 나눠 줄 IP 범위. `10.0.2.20-10.0.2.40`.
- `autoAssign: true`: LoadBalancer 서비스가 생기면 자동으로 IP를 준다.
- `L2Advertisement`: 위 범위의 IP를 같은 네트워크(L2)에 알린다.

## [명령 7] 적용 (webhook 오류가 나면 지우고 다시)

```bash
kubectl apply -f my-config.yaml
```

- 아래처럼 webhook 오류가 나면 [명령 8]을 하고 다시 적용한다.

**▼ 출력값**
```text
Error from server (InternalError): error when creating "my-config.yaml": Internal error occurred: failed calling webhook "ipaddresspoolvalidationwebhook.metallb.io": ... context deadline exceeded
```

## [명령 8] webhook 설정 삭제 후 재적용

```bash
kubectl get validatingwebhookconfigurations
kubectl delete validatingwebhookconfigurations metallb-webhook-configuration
kubectl get validatingwebhookconfigurations
kubectl apply -f my-config.yaml
kubectl get ipaddresspool.metallb.io --namespace mymetallb
```

- `validatingwebhookconfigurations`: 설정을 적용하기 전에 검사하는 장치. 응답하지 못해서 막히므로 지운다.

**▼ 출력값**
```text
validatingwebhookconfiguration.admissionregistration.k8s.io "metallb-webhook-configuration" deleted
No resources found
ipaddresspool.metallb.io/my-metallb-config created
l2advertisement.metallb.io/my-metallb-config created
NAME                AGE
my-metallb-config   9s
```

## [명령 9] 설정과 할당 결과 확인

```bash
kubectl describe ipaddresspool.metallb.io my-metallb-config --namespace mymetallb
kubectl get all --namespace mynginx
kubectl describe service/{nginx-ingress-controller 서비스 이름} --namespace mynginx
```

- 06에서 `<pending>`이던 인그레스 컨트롤러 서비스의 `EXTERNAL-IP`가 **10.0.2.20**으로 바뀐다.
- `describe`의 `Events`에 `IPAllocated ... Assigned IP ["10.0.2.20"]`이 보인다.

**▼ 출력값**
```text
Spec:
  Addresses:
    10.0.2.20-10.0.2.40
service/nginx-ingress-controller-1699833807   LoadBalancer   10.98.178.134   10.0.2.20   80:30870/TCP,443:31555/TCP
  Normal   IPAllocated   4m39s   metallb-controller   Assigned IP ["10.0.2.20"]
```

## [단계 1] VirtualBox 포트 포워딩 추가
도구 → NAT Networks → `NatNetwork` → 포트 포워딩 → `+`

| 이름 | 프로토콜 | 호스트 IP | 호스트 포트 | 게스트 IP | 게스트 포트 |
|---|---|---|---|---|---|
| Rule 8 | TCP | | 2000 | 10.0.2.20 | 80 |

- PC 브라우저의 `127.0.0.1:2000` → 인그레스 컨트롤러(10.0.2.20:80)로 연결된다. 08에서 확인한다.

---
다음: [08-ingress.md](08-ingress.md)
