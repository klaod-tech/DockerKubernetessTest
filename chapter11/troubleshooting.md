# 11장 오류와 해결 모음

문서별로 정리했다. 각 문서 맨 위의 "막히면" 링크로 들어온다.

## 01-prepare.md

| 상황 | 설명 |
|---|---|
| `helm ls -n mymetallb`가 비어 있음 | 9장 07을 안 했거나 지웠다. 9장 07을 다시 한다. |
| `git-all` 설치가 오래 걸림 | 관련 패키지가 많아서다. `sudo apt install git`만 해도 이 장 실습은 된다. |

## 02-github-actions.md

| 상황 | 설명 |
|---|---|
| `git clone`이 `Could not resolve host: 깃허브.com` | 책 인쇄 문제. 주소는 깃허브 화면의 Code 버튼에서 복사한 것을 쓴다. 문서는 고친 명령으로 반영해 두었다(★ 변경). |
| `git push`가 `Support for password authentication was removed` | 깃허브는 비밀번호 push를 막았다. 문서는 고친 명령으로 반영해 두었다(★ 변경). 이전 수강생은 깃허브 Settings → Developer settings → Personal access tokens에서 토큰(`repo`, `workflow` 권한)을 만들어 Password 자리에 넣었다. 토큰은 문서·레포에 적지 않는다. |
| push는 됐는데 `refusing to allow a Personal Access Token to create or update workflow` | 토큰에 `workflow` 권한이 없다. 권한을 추가해 다시 만든다. |
| Actions에서 `Node.js 16 actions are deprecated` 경고 | `checkout@v3`, `setup-python@v3`가 오래된 버전이라 나오는 경고이다. 실행은 된다. |
| `Test Flask app` 단계가 `Failed to connect` | 컨테이너가 10초 안에 안 떴다. `sleep` 값을 늘리거나 Dockerfile의 포트(8001)를 확인한다. |
| `Updates were rejected because the remote contains work` | 웹에서 만든 `main.yml` 커밋이 로컬에 없다. `git pull` 후 다시 push. |

## 03-argocd-install.md

| 상황 | 설명 |
|---|---|
| `tar: argo-cd-5.51.1.tgz: Cannot open` | 최신 차트를 받아 파일 이름이 다르다. `ls`로 확인한다. 문서는 고친 명령으로 반영해 두었다(★ 변경). |
| `kubectl patch`가 `NotFound` | 서비스 이름이 다르다. `kubectl get svc -n myargocd`에서 `...-argocd-server` 이름을 복사한다. |
| EXTERNAL-IP가 `<pending>` | MetalLB 문제. 9장 troubleshooting 07 참고. |
| `secrets "argocd-initial-admin-secret" not found` | 설치 직후 잠시 없을 수 있다. 1분 뒤 다시. 비밀번호를 바꾼 뒤 지웠다면 다시 볼 수 없다. |
| 브라우저가 `ERR_EMPTY_RESPONSE`나 무한 리다이렉트 | `https://127.0.0.1:2001`로 들어가 본다. 또는 포트 포워딩 게스트 포트를 443으로 바꾼다. |

## 04-argocd-deploy.md

| 상황 | 설명 |
|---|---|
| `src refspec main does not match any` | 로컬 브랜치가 `master`이다. `git branch -M main` 후 다시 push. 문서는 고친 명령으로 반영해 두었다(★ 변경). |
| CONNECTION STATUS가 `Failed` | 저장소 주소 오타 또는 Private 저장소. Public으로 만들거나 주소 끝 `.git` 유무를 바꿔 본다. |
| SYNC 후 `namespaces "nginx-argocd-test02" not found` | **AUTO-CREATE NAMESPACE**를 체크하지 않았다. 앱 설정에서 켜거나 `kubectl create namespace nginx-argocd-test02`. |
| 상태가 `Unknown`, `ComparisonError` | Path를 비웠거나 잘못 넣었다. `.`을 넣는다. |
| 앱을 지웠는데 파드가 남음 | 삭제 창의 전파 정책이 `Non-cascading`이었다. 네임스페이스를 지우면 함께 지워진다. |
