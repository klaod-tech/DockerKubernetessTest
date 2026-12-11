# 03. ArgoCD 설치 (교재 11.3.1)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/app/argocd/argo-cd-5.51.1`

## 핵심 개념
- **ArgoCD**: 깃허브 저장소에 있는 YAML을 지켜보다가 클러스터를 그 내용과 같게 맞춰 주는 배포 도구(GitOps).
- 설치하면 웹 화면이 생기고, 처음 로그인 계정은 `admin` / 자동 생성된 비밀번호(시크릿에 저장)이다.
- 기본 서비스 타입이 ClusterIP라서 밖에서 들어오도록 LoadBalancer로 바꾼다(MetalLB가 IP를 준다).

---

## [명령 1] [server1] 저장소 추가와 검색

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm search repo argo
```

**▼ 출력값**
```text
NAME            CHART VERSION   APP VERSION   DESCRIPTION
argo/argo-cd    5.51.1          v2.9.0        A Helm chart for Argo CD, a declarative, GitOps...
```

## [명령 2] [server1] 폴더 만들기

```bash
cd work/
ls
cd app/
ls
mkdir argocd
cd argocd/
```

## [명령 3] [server1] 차트 내려받기

```bash
helm pull argo/argo-cd --version 5.51.1  # ★ 변경 (책: helm pull argo/argo-cd)
ls
tar xvfz argo-cd-5.51.1.tgz
ls
mv argo-cd argo-cd-5.51.1
ls
cd argo-cd-5.51.1/
ls
cp values.yaml my-values.yaml
ls
```

- `--version 5.51.1`: 책과 같은 차트 버전을 받는다. 빼면 최신 차트가 받아져 파일·폴더 이름과 설정 줄 번호가 책과 달라진다.

## [명령 4] [server1] 네임스페이스와 설치

```bash
kubectl create namespace myargocd
kubectl get namespace
helm install --namespace myargocd --generate-name argo/argo-cd --version 5.51.1 -f my-values.yaml  # ★ 변경 (책: helm install --namespace myargocd --generate-name argo/argo-cd -f my-values.yaml)
```

- 출력 끝의 NOTES에 접속 방법과 초기 비밀번호 확인 명령이 나온다.

**▼ 출력값**
```text
NAME: argo-cd-1700011433
NAMESPACE: myargocd
STATUS: deployed
...
After reaching the UI the first time you can login with username: admin and the random password generated during the installation.
```

## [명령 5] [server1] 설치 확인

```bash
kubectl get all --namespace myargocd
```

- 파드가 모두 `Running`이면 된다. `service/argo-cd-...-argocd-server`가 `ClusterIP`인 것을 확인한다.

## [명령 6] [server1] 서비스를 LoadBalancer로 바꾸기

```bash
kubectl patch svc {릴리스 이름}-argocd-server -n myargocd -p '{"spec": {"type": "LoadBalancer"}}'
kubectl get svc --namespace myargocd
```

- `{릴리스 이름}`: [명령 4] 출력의 `NAME`(책은 `argo-cd-1700011433`).
- `kubectl patch`: 오브젝트의 일부 값만 바꾼다. 여기서는 `spec.type`.
- `EXTERNAL-IP`에 MetalLB가 준 IP(책은 **10.0.2.21**)를 메모한다.

**▼ 출력값**
```text
service/argo-cd-1700011433-argocd-server patched
argo-cd-1700011433-argocd-server   LoadBalancer   10.106.113.173   10.0.2.21   80:30209/TCP,443:30190/TCP   4m6s
```

## [명령 7] [server1] 초기 비밀번호 확인

```bash
kubectl -n myargocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

- 시크릿에 저장된 값은 base64로 인코딩되어 있어서 `base64 -d`로 풀어서 본다.
- 출력된 문자열(줄바꿈 없이 프롬프트 바로 앞에 붙어 나온다)을 메모한다.

## [단계 1] [윈도우] VirtualBox 포트 포워딩 추가
도구 → NAT Networks → `NatNetwork` → 포트 포워딩 → `+`

| 이름 | 프로토콜 | 호스트 IP | 호스트 포트 | 게스트 IP | 게스트 포트 |
|---|---|---|---|---|---|
| Rule 9 | TCP | | 2001 | 10.0.2.21 | 80 |

- 게스트 IP는 [명령 6]에서 받은 EXTERNAL-IP로 쓴다.

## [단계 2] [윈도우] 로그인
- 브라우저 `127.0.0.1:2001` → "연결이 비공개로 설정되어 있지 않습니다" 경고 → **고급** → **127.0.0.1(안전하지 않음)(으)로 이동**.
- Username `admin`, Password는 [명령 7]의 값 → **SIGN IN**.
- `No applications available to you just yet` 화면이 나오면 성공.

---
다음: [04-argocd-deploy.md](04-argocd-deploy.md)
