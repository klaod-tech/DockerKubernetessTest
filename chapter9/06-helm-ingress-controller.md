# 06. 헬름과 nginx 인그레스 컨트롤러 (교재 9.6.1\~9.6.4)

> ✅ **이 PC는 실습 환경이 이미 구축되어 있다** (`../setting/` 참고). 아래 설치 명령을 다시 실행하면 버전이 바뀌거나 충돌할 수 있어서 **설치 명령은 지웠다.** 확인만 한다.
> 원래 설치 과정 기록: `../setting/04-k8s-addons.md`

## [명령 1] [server1] 헬름 확인

```bash
helm version --short
```

- `v3.x`가 나오면 된다.

## [명령 2] [server1] 인그레스 컨트롤러 확인

```bash
kubectl get pods -n mynginx; kubectl get svc -n mynginx
```

- 파드 두 개가 `Running`이고, LoadBalancer 서비스가 있으면 된다.

---
다음: [07-metallb.md](07-metallb.md)
