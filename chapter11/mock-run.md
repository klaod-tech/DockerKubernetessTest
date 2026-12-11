# 11장 모의 실행 기록

> **실제 VM에서 돌린 결과가 아니다.** 앞 장까지 끝낸 학생이 이 장 문서를 그대로 따라 했다고 가정한 예상 화면과 막힐 만한 곳이다. IP·ID·시간·파드 이름 뒤 글자는 사람마다 다르다.

## 실제로 돌려 본 것
| 돌려 본 것 | 결과 |
|---|---|
| `flask-test.yml`의 앱 부분: flask 2.3.1 + gunicorn 20.1.0(파이썬 3.11), `gunicorn main:app --bind 0.0.0.0:8001` 후 10초 뒤 `curl` | `hello world!` (워크플로의 Test 단계와 같은 결과) |
| argo-cd 차트 5.51.1 | 저장소에 있음 |

깃허브 액션 자체(깃허브 서버에서 도는 부분)와 ArgoCD 화면은 돌려 볼 수 없었다.

## 판정 요약
| 문서 | 판정 | 주의 |
|---|---|---|
| 01-prepare | 통과 | |
| 02-github-actions | 통과 | push 비밀번호 자리에 토큰(`repo`, `workflow` 권한). 웹에서 만든 `main.yml` 커밋이 있으므로 clone 후 작업하면 충돌 없음 |
| 03-argocd-install | 통과 | 서비스 이름은 `{릴리스 이름}-argocd-server`. 브라우저 보안 경고는 "고급 → 이동" |
| 04-argocd-deploy | 통과 | **AUTO-CREATE NAMESPACE** 체크, Path는 `.` |

## 주요 화면
```text
eevee@myserver01:~/work/ch11/ex01/github-actions-practice$ git push
Username for 'https://github.com': {깃허브 ID}
Password for 'https://{깃허브 ID}@github.com': (토큰 붙여 넣기)
   eb3e4b5..f80a314  main -> main
(깃허브 Actions) flask docker test → build → Test Flask app
hello world!
eevee@myserver01:~/work/app/argocd/argo-cd-5.51.1$ kubectl get svc -n myargocd
argo-cd-1700011433-argocd-server   LoadBalancer   10.106.113.173   10.0.2.21   80:30209/TCP,443:30190/TCP
(ArgoCD) nginx-test02 → SYNC → Healthy / Synced
```

## 주의할 곳
- Actions 로그에 `Node.js 16 actions are deprecated` 경고가 뜰 수 있다(`@v3` 액션). 실패가 아니다.
- 04에서 `git init` 후 `git branch -M main`을 빼면 `src refspec main does not match any`.
