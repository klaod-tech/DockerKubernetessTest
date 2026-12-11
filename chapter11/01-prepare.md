# 01. 사전 준비 (교재 11.2)

> 막히면 [troubleshooting.md](troubleshooting.md)

## 핵심 개념
- ArgoCD는 LoadBalancer 서비스로 열 것이라 MetalLB(9장 07)가 살아 있어야 한다.
- 깃은 소스 코드의 변경 기록을 관리하는 프로그램, 깃허브는 그 기록을 올려 두는 웹 서비스이다.

---

## [명령 1] [server1] MetalLB 확인 (11.2.1)

```bash
helm ls --namespace mymetallb
kubectl get all --namespace mymetallb
```

**▼ 출력값**
```text
NAME                 NAMESPACE   REVISION   STATUS     CHART             APP VERSION
metallb-1699835903   mymetallb   1          deployed   metallb-0.13.12   v0.13.12
```

## [단계 1] [윈도우] 깃허브 가입 (11.2.2)
- `github.com` → **Sign up**으로 가입한다. 계정이 있으면 **Sign in**.

---

## [명령 2] [server1] 깃 설치와 사용자 설정 (11.2.3)

```bash
sudo apt install git-all
git config --global user.name {이름}
git config --global user.email {이메일 주소}
cd work/
ls
git init
```

- `git config --global`: 커밋 기록에 남길 이름·이메일. 깃허브 가입 정보와 같게 적는 것이 좋다.
- `git init`: 현재 폴더를 깃 저장소로 만든다(`.git` 폴더 생성).

**▼ 출력값**
```text
Initialized empty Git repository in /home/eevee/work/.git/
```

---
다음: [02-github-actions.md](02-github-actions.md)
