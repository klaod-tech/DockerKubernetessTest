# 07. MetalLB로 LoadBalancer 구성 (교재 9.6.5)

> ✅ **이 PC는 실습 환경이 이미 구축되어 있다** (`../setting/` 참고). 아래 설치 명령을 다시 실행하면 버전이 바뀌거나 충돌할 수 있어서 **설치 명령은 지웠다.** 확인만 한다.
> 원래 설치 과정 기록: `../setting/04-k8s-addons.md`

## [명령 1] [server1] MetalLB 확인

```bash
kubectl get pods -n mymetallb; kubectl get ipaddresspool.metallb.io -n mymetallb
```

- controller 1개·speaker 3개가 `Running`, IP 풀 `my-metallb-config`가 있으면 된다.

## [명령 2] [server1] 외부 IP 확인

```bash
kubectl get svc -n mynginx
```

- 인그레스 컨트롤러 EXTERNAL-IP가 `10.0.2.20`이면 된다. 윈도우 브라우저 `127.0.0.1:2000`이 `404 Not Found`면 정상.

---
다음: [08-ingress.md](08-ingress.md)
