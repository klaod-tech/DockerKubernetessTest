# 04. ArgoCD로 깃허브 저장소 배포 (교재 11.3.2)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch11/ex02`

## 핵심 개념
- 깃허브 저장소(`argocd-practice`)에 디플로이먼트·서비스 YAML을 올리고, ArgoCD에 "이 저장소 내용을 이 네임스페이스에 배포하라"는 **애플리케이션**을 만든다.
- **SYNC**: 저장소 내용대로 클러스터를 맞춘다. 상태 `Synced`는 저장소와 클러스터가 같다는 뜻, `OutOfSync`는 다르다는 뜻이다.
- **Healthy**: 배포된 오브젝트가 정상 동작 중.

---

## [단계 1] [윈도우] 저장소 만들기
- 깃허브 → **New repository** → 이름 `argocd-practice`, **Public** → **Create repository**.

## [명령 1] [server1] ex02 폴더

```bash
cd work/ch11/
ls
mkdir ex02
ls
cd ex02
```

## [파일] [server1] \~/work/ch11/ex02/deployment.yml

```bash
vim deployment.yml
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

- 9장과 같은 nginx 디플로이먼트(파드 3개, nginx:1.24).

## [파일] [server1] \~/work/ch11/ex02/service.yml

```bash
vim service.yml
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

- 책 화면의 프롬프트는 `~/work/ch11/argocd$`로 찍혀 있지만 ex02 폴더에 만든다.

## [명령 2] [server1] 깃 저장소로 만들고 올리기

```bash
ls
git init
git remote add origin https://github.com/{깃허브 ID}/argocd-practice.git  # ★ 변경 (책: git remote add origin https://깃허브.com/losskatsu/argocd-practice.git)
git add .
git commit -m "argocd-practice"
git branch -M main  # ★ 변경 (책: 없음)
git push -u origin main
```

- `git remote add origin 주소`: 이 폴더를 깃허브 저장소(`origin`)와 연결한다.
- `git branch -M main`: `git init` 기본 브랜치가 `master`인 경우 이름을 `main`으로 바꾼다(이미 main이면 변화 없음).
- push 때 Password에는 02에서 만든 개인 액세스 토큰을 넣는다.
- `push -u origin main`: main 브랜치를 올리고, 다음부터는 `git push`만 쳐도 되게 연결해 둔다.

## [단계 2] [윈도우] 업로드 확인
- 깃허브 `argocd-practice` 저장소에 `deployment.yml`, `service.yml`이 보이면 된다.

---

## [단계 3] [윈도우] ArgoCD에 저장소 연결
- ArgoCD 왼쪽 메뉴 **Settings** → **Repositories** → **CONNECT REPO**.

| 항목 | 입력·선택 |
|---|---|
| Choose your connection method | **VIA HTTPS** |
| Type | `git` |
| Project | `default` |
| Repository URL | `https://github.com/{깃허브 ID}/argocd-practice` |

- 위쪽 **CONNECT** 클릭 → 목록의 CONNECTION STATUS가 **Successful**이면 된다.

## [단계 4] [윈도우] 애플리케이션 만들기
- 왼쪽 **Applications** → **NEW APP**.

| 항목 | 입력·선택 |
|---|---|
| Application Name | `nginx-test02` |
| Project Name | `default` |
| SYNC POLICY | `Manual` |
| SYNC OPTIONS | **AUTO-CREATE NAMESPACE** 체크 |
| Repository URL | [단계 3]에서 연결한 저장소 |
| Revision | `HEAD` |
| Path | `.` (저장소 맨 위 폴더) |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `nginx-argocd-test02` |

- 위쪽 **CREATE** 클릭. 처음엔 `Missing`, `OutOfSync`이다.

## [단계 5] [윈도우] 동기화
- 애플리케이션 카드의 **SYNC** → 오른쪽 창의 **SYNCHRONIZE**.
- 카드가 `Healthy`, `Synced`가 되면 배포 완료.

## [명령 3] [server1] 터미널에서 확인

```bash
kubectl get namespace
kubectl get all --namespace nginx-argocd-test02
```

**▼ 출력값**
```text
nginx-argocd-test02   Active   43s
pod/deploy-test01-78576688b4-4tbmt   1/1   Running   0   102s
service/web-service   ClusterIP   10.100.245.172   <none>   80/TCP   102s
deployment.apps/deploy-test01   3/3   3   3   102s
```

---

## [단계 6] [윈도우] 화면에서 파드 개수 바꾸기
- 애플리케이션 카드 클릭 → 트리에서 `deploy-test01`(deploy) 클릭 → **LIVE MANIFEST** → **EDIT**.
- `spec.replicas: 3`을 `1`로 고치고 **SAVE**.
- 파드가 1개로 줄고, 저장소(3개)와 달라져서 상태가 `OutOfSync`로 바뀐다.

## [단계 7] [윈도우] 애플리케이션 삭제
- 애플리케이션 카드의 **DELETE** → 확인 칸에 앱 이름 `nginx-test02` 입력 → **OK**.

## [명령 4] [server1] 정리

```bash
kubectl get all --namespace nginx-argocd-test02
kubectl delete namespace nginx-argocd-test02
```

**▼ 출력값**
```text
No resources found in nginx-argocd-test02 namespace.
namespace "nginx-argocd-test02" deleted
```

---
다음: [../chapter12/README.md](../chapter12/README.md)
