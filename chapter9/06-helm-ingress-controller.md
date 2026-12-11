# 06. 헬름과 nginx 인그레스 컨트롤러 (교재 9.6.1\~9.6.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/app/helm`, `work/app/nginx-ingress-controller`

## 핵심 개념
- **헬름(Helm)**: 여러 YAML을 묶은 "차트"를 내려받아 한 번에 설치하는 쿠버네티스용 패키지 관리자. `apt`와 비슷하게 저장소 추가 → 검색 → 설치 순서로 쓴다.
- **인그레스**: 주소 경로(`/test01`, `/test02`)에 따라 다른 서비스로 보내 주는 규칙. 규칙을 실제로 처리하는 프로그램이 **인그레스 컨트롤러**이고, 여기서는 nginx 인그레스 컨트롤러를 헬름으로 설치한다.
- 앞으로 설치하는 프로그램은 각각 전용 **네임스페이스**에 넣어 default와 섞이지 않게 한다.

---

## [명령 1] 헬름 설치

```bash
cd ~/work
mkdir app
cd app
mkdir helm
cd helm
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
helm version
```

- `get_helm.sh`: 헬름 공식 설치 스크립트를 받아 실행 권한(`chmod 700`)을 주고 실행한다.

**▼ 출력값**
```text
helm installed into /usr/local/bin/helm
version.BuildInfo{Version:"v3.x.x", ...}
```

## [명령 2] bitnami 저장소 추가

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm repo list
```

**▼ 출력값**
```text
"bitnami" has been added to your repositories
NAME    URL
bitnami https://charts.bitnami.com/bitnami
```

---

## [명령 3] 인그레스 컨트롤러 차트 찾기

```bash
cd ~/work/app
mkdir nginx-ingress-controller
cd nginx-ingress-controller
helm search repo nginx
```

**▼ 출력값**
```text
NAME                                CHART VERSION   APP VERSION   DESCRIPTION
bitnami/nginx                       15.x.x          1.25.x        NGINX Open Source is a web server ...
bitnami/nginx-ingress-controller    9.9.2           1.9.3         NGINX Ingress Controller is an Ingress ...
```

- 책은 차트 9.9.2 기준이다. 지금 검색하면 더 높은 버전이 보인다.

## [명령 4] 차트 내려받기와 압축 풀기

```bash
helm pull bitnami/nginx-ingress-controller --version 9.9.2  # ★ 변경 (책: helm pull bitnami/nginx-ingress-controller)
ls
tar xvfz nginx-ingress-controller-9.9.2.tgz
ls
mv nginx-ingress-controller nginx-ingress-controller-9.9.2
ls
```

- `--version 9.9.2`: 책과 같은 차트 버전을 받는다. 빼면 최신 차트가 받아져 파일·폴더 이름과 설정 줄 번호가 책과 달라진다.

- `helm pull`: 차트를 `.tgz` 파일로 내려받는다(설치는 아직 안 한다).
- `tar xvfz`: 압축을 푼다. 폴더 이름에 버전이 없어서 `mv`로 붙인다.

## [명령 5] 설정 파일 복사

```bash
cd nginx-ingress-controller-9.9.2/
ls
cp values.yaml my-values.yaml
ls
```

- `values.yaml`: 차트의 기본 설정. 원본은 두고 `my-values.yaml`에 고친다. 이 실습에서는 바꿀 것이 없다.

**▼ 출력값**
```text
Chart.lock  charts  Chart.yaml  my-values.yaml  README.md  templates  values.yaml
```

## [명령 6] 네임스페이스 만들기

```bash
kubectl get namespace
kubectl create namespace mynginx
kubectl get namespace
```

**▼ 출력값**
```text
namespace/mynginx created
NAME              STATUS   AGE
...
mynginx           Active   5s
```

## [명령 7] 설치

```bash
helm install --namespace mynginx --generate-name bitnami/nginx-ingress-controller --version 9.9.2 -f my-values.yaml \
  --set global.security.allowInsecureImages=true \
  --set image.repository=bitnamilegacy/nginx-ingress-controller \
  --set defaultBackend.image.repository=bitnamilegacy/nginx  # ★ 변경 (책: helm install --namespace mynginx --generate-name bitnami/nginx-ingress-controller -f my-values.yaml)
```

- `--namespace mynginx`: 이 네임스페이스에 설치한다.
- `--generate-name`: 릴리스 이름을 `nginx-ingress-controller-1699833807`처럼 자동으로 만든다(숫자는 사람마다 다르다).
- `--version 9.9.2`: 책과 같은 차트 버전으로 설치한다. 저장소 이름(`bitnami/...`)으로 설치하면 버전을 안 붙일 때 최신 차트가 설치된다.
- `--set ...` 세 줄: bitnami 이미지가 `bitnamilegacy` 저장소로 옮겨져서 이미지 위치를 바꿔 준다. 첫 줄은 원래 저장소가 아닌 이미지를 허용하는 설정이다.
- `-f my-values.yaml`: 내 설정 파일을 적용한다. 지울 때는 `helm uninstall {릴리스 이름} -n mynginx`.

**▼ 출력값**
```text
NAME: nginx-ingress-controller-1699833807
NAMESPACE: mynginx
STATUS: deployed
CHART NAME: nginx-ingress-controller
CHART VERSION: 9.9.2
```

## [명령 8] 설치 확인

```bash
helm ls
helm ls --namespace mynginx
kubectl get all
kubectl get all --namespace mynginx
```

- `helm ls`만 치면 default 네임스페이스만 봐서 비어 있다. `--namespace`를 꼭 붙인다.
- `service/nginx-ingress-controller-...`의 `EXTERNAL-IP`가 `<pending>`이다. 외부 IP를 나눠 줄 프로그램이 없어서이며 07(MetalLB)에서 해결한다.

**▼ 출력값**
```text
pod/nginx-ingress-controller-1699833807-74cc56dbdf-pmd27            1/1   Running
pod/nginx-ingress-controller-1699833807-default-backend-5c6f74k9cvs 1/1   Running
service/nginx-ingress-controller-1699833807   LoadBalancer   10.98.178.134   <pending>   80:30870/TCP,443:31555/TCP
```

---
다음: [07-metallb.md](07-metallb.md)
