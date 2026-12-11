# 9장 모의 실행 기록

> **실제 VM에서 돌린 결과가 아니다.** 앞 장까지 끝낸 학생이 이 장 문서를 그대로 따라 했다고 가정한 예상 화면과 막힐 만한 곳이다. IP·ID·시간·파드 이름 뒤 글자는 사람마다 다르다.

## 실제로 검사한 것
- 9장 YAML 전부: 문법 오류 없음. 디플로이먼트 `matchLabels` = 파드 라벨, 서비스 `selector` → 같은 라벨의 디플로이먼트·스테이트풀셋 있음, 인그레스 → 같은 이름의 서비스 있음, PVC·`volumeClaimTemplates` → 같은 `storageClassName`의 PV 있음.
- 헬름 차트 nginx-ingress-controller 9.9.2, metallb 0.13.12가 저장소에 있음. 9.9.2가 쓰는 이미지 `bitnamilegacy/nginx-ingress-controller:1.9.3-debian-11-r0`, `bitnamilegacy/nginx:1.25.2-debian-11-r47`가 Docker Hub에 있음.

## 판정 요약
| 문서 | 판정 | 주의 |
|---|---|---|
| 01-basic | 통과 | `--restart=Always` hello-world는 `CrashLoopBackOff`가 정상 |
| 02-deployment | 통과 | |
| 03-service | 통과 | 포트 포워딩 31051·31061. ex07(127.0.0.1:80)은 5·6장 Nginx 컨테이너가 80을 잡고 있으면 안 됨 → `docker container ls`로 확인 후 멈춤 |
| 04-volume | 통과 | NFS 파드는 myserver02에서만 붙는다(`/etc/exports`에 10.0.2.5만 허용) |
| 05-statefulset | 통과 | vol03의 두 번째 파드 `Pending`은 의도된 결과 |
| 06-helm-ingress-controller | 통과 | |
| 07-metallb | 통과 | webhook 오류 → 문서대로 삭제 후 재적용 |
| 08-ingress | 통과 | `/test01`, `/test02` 모두 nginx 화면 |
| 09-job-cronjob | 통과 | 크론잡은 꼭 지운다 |

## 주요 화면
```text
eevee@myserver01:~/work/ch09/ex02$ kubectl apply -f deploy-test01.yml
deployment.apps/deploy-test01 created
eevee@myserver01:~/work/ch09/ex04$ kubectl rollout undo deployment deploy-test01
deployment.apps/deploy-test01 rolled back
eevee@myserver01:~/work/ch09/ex06$ kubectl get svc
web-service-nodeport   NodePort   10.98.17.4   <none>   80:31001/TCP   5s
eevee@myserver01:~/work/ch09/ex11$ kubectl get pv,pvc
persistentvolume/pv-01   100Mi   RWO   Retain   Bound   default/pvc-01   pv-test-01
eevee@myserver01:~/work/ch09/ex12$ kubectl get pod
sfs-test01-0   1/1   Running   0   20s
sfs-test01-1   0/1   Pending   0   10s          ← vol03 실습에서는 정상
eevee@myserver01:~/work/ch09/ex14$ kubectl get ingress
ingress-test02   nginx   *   10.0.2.6   80   1m
eevee@myserver01:~/work/ch09/ex15$ kubectl logs cronjob-test02-28331504-mbcxn
Hello Kubernetes!
```

## 주의할 곳
- 04 [명령 3]: myserver03 홈에 `work` 폴더가 없으면 `mkdir work/volhost01`이 실패한다 → `mkdir -p work/volhost01`(문서에 적어 둠).
- 05: hostPath PV(`pv-sfs01`)는 파드가 뜬 노드의 폴더를 쓴다. 04에서 03에만 폴더를 만들었어도 `DirectoryOrCreate`라 다른 노드에서도 새로 만들어져 실행은 된다.
