# 04. (선택) 헬름·인그레스 컨트롤러·MetalLB (교재 9.6.3\~9.6.5)

> 설명·출력값: [../chapter9/06-helm-ingress-controller.md](../chapter9/06-helm-ingress-controller.md), [07-metallb.md](../chapter9/07-metallb.md) / 막히면 [../chapter9/troubleshooting.md](../chapter9/troubleshooting.md)
> 9장 08(인그레스)부터 10·11·12장까지 계속 쓰는 설치이다. myserver01에서 실행한다.

---

## [명령 1] 헬름 설치

```bash
mkdir -p ~/work/app/helm
cd ~/work/app/helm
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
helm version
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add metallb https://metallb.github.io/metallb
helm repo update
```

- 책은 `metallb` 저장소를 9.6.5에서 추가한다. 미리 한 번에 추가해도 결과는 같다.

## [명령 2] nginx 인그레스 컨트롤러

```bash
mkdir -p ~/work/app/nginx-ingress-controller
cd ~/work/app/nginx-ingress-controller
helm pull bitnami/nginx-ingress-controller --version 9.9.2  # ★ 변경 (책: helm pull bitnami/nginx-ingress-controller)
tar xvfz nginx-ingress-controller-9.9.2.tgz
mv nginx-ingress-controller nginx-ingress-controller-9.9.2
cd nginx-ingress-controller-9.9.2/
cp values.yaml my-values.yaml
kubectl create namespace mynginx
helm install --namespace mynginx --generate-name bitnami/nginx-ingress-controller --version 9.9.2 -f my-values.yaml \
  --set global.security.allowInsecureImages=true \
  --set image.repository=bitnamilegacy/nginx-ingress-controller \
  --set defaultBackend.image.repository=bitnamilegacy/nginx  # ★ 변경 (책: helm install --namespace mynginx --generate-name bitnami/nginx-ingress-controller -f my-values.yaml)
kubectl get all --namespace mynginx
```

- 서비스 EXTERNAL-IP가 `<pending>`인 것은 정상이다. 다음 명령(MetalLB) 후 채워진다.

## [명령 3] strictARP 켜기

```bash
kubectl get configmap kube-proxy -n kube-system -o yaml | \
sed -e "s/strictARP: false/strictARP: true/" | \
kubectl apply -f - -n kube-system
kubectl get configmap kube-proxy -n kube-system -o yaml | grep strictARP
```

## [명령 4] MetalLB 설치

```bash
mkdir -p ~/work/app/metallb
cd ~/work/app/metallb
helm pull metallb/metallb --version 0.13.12  # ★ 변경 (책: helm pull metallb/metallb)
tar xvfz metallb-0.13.12.tgz
mv metallb metallb-0.13.12
cd metallb-0.13.12/
cp values.yaml my-values.yaml
kubectl create namespace mymetallb
helm install --namespace mymetallb --generate-name metallb/metallb --version 0.13.12 -f my-values.yaml  # ★ 변경 (책: helm install --namespace mymetallb --generate-name metallb/metallb -f my-values.yaml)
kubectl get all --namespace mymetallb
```

- controller 1개, speaker 3개가 `Running`이 될 때까지 기다린다.

## [파일] \~/work/app/metallb/metallb-0.13.12/my-config.yaml

```bash
vim my-config.yaml
```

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

## [명령 5] IP 범위 적용

```bash
kubectl apply -f my-config.yaml
```

- `failed calling webhook` 오류가 나면:

```bash
kubectl delete validatingwebhookconfigurations metallb-webhook-configuration
kubectl apply -f my-config.yaml
```

## [명령 6] 확인

```bash
kubectl get ipaddresspool.metallb.io --namespace mymetallb
kubectl get svc --namespace mynginx
```

- 인그레스 컨트롤러 서비스 EXTERNAL-IP가 `10.0.2.20`이면 끝.

## [단계 1] VirtualBox 포트 포워딩
도구 → NAT Networks → `NatNetwork` → 포트 포워딩 → `+`

| 이름 | 프로토콜 | 호스트 IP | 호스트 포트 | 게스트 IP | 게스트 포트 |
|---|---|---|---|---|---|
| Rule 8 | TCP | | 2000 | 10.0.2.20 | 80 |

- 이 시점에 브라우저 `127.0.0.1:2000`은 `404 Not Found`가 정상이다(인그레스 규칙이 아직 없음).

---
다음: [../README.md](../README.md)
