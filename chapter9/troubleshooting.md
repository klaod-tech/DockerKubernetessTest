# 9장 오류와 해결 모음

문서별로 정리했다. 각 문서 맨 위의 "막히면" 링크로 들어온다.

## 01-basic.md

| 상황 | 설명 |
|---|---|
| `kubectl delete pod`가 끝나지 않음 | `Ctrl + C` 후 `--grace-period=0 --force`를 붙인다. |
| 파드가 `ContainerCreating`에서 오래 멈춤, 이벤트에 calico `Unauthorized` | calico-node 파드가 꼬였다. `kubectl get pod --namespace calico-system`으로 이름을 보고 `kubectl delete pod calico-node-xxxxx --namespace calico-system`으로 지우면 새로 뜬다(책 NOTE). |
| `ErrImagePull` / `429 Too Many Requests` | 도커 허브 다운로드 제한. 8장 troubleshooting 05의 429 항목 참고. |

## 02-deployment.md

| 상황 | 설명 |
|---|---|
| `selector does not match template labels` | `matchLabels`와 `template.metadata.labels` 값이 다르다. |
| `field is immutable` | 이미 있는 디플로이먼트의 `selector`를 바꿨다. 지우고(`kubectl delete -f`) 다시 apply. |
| `rollout undo` 후에도 버전이 그대로 | `describe`의 `Image:` 줄을 본다. 되돌릴 이전 기록이 없으면(처음 apply 직후) 바뀌지 않는다. |

## 03-service.md

| 상황 | 설명 |
|---|---|
| ClusterIP로 curl이 멈춤 | 디플로이먼트를 안 띄웠거나 라벨이 다르다. `kubectl get endpoints`에 파드 IP가 있는지 본다. |
| `provided port is already allocated` | 31001·31002를 다른 서비스가 쓰고 있다. 앞 서비스를 지운다. |
| `127.0.0.1:31051`이 안 열림 | 포트 포워딩 게스트 IP·포트 오타. 게스트 포트는 31001이다. |
| `127.0.0.1:80`이 안 열림(ex07) | 1장 포트 포워딩(80 → 10.0.2.4:80)이 있는지, 5·6장의 nginx 컨테이너가 80을 차지하고 있지 않은지(`docker container ls`) 확인한다. |
| ExternalName curl이 `Could not resolve host` | coreDNS 문제. [03-service.md](03-service.md)의 [명령 14] "coreDNS 점검"을 한다. |

## 04-volume.md

| 상황 | 설명 |
|---|---|
| hostPath 파드가 `Pending` | `nodeSelector`의 노드 이름 오타. `kubectl get nodes --show-labels`와 비교한다. |
| NFS 파드가 `ContainerCreating`에서 멈춤, `mount failed` | ① 노드에 `nfs-common` 미설치 ② `/etc/exports`의 IP가 파드가 뜬 노드와 다름 ③ `nfs-server` 재시작 안 함. `kubectl describe pod nginx-volume-04`의 Events를 본다. |
| PVC가 `Pending` | PV와 `storageClassName`이 다르거나 요청 크기가 PV보다 크다. |
| PV를 지웠다 다시 만들면 `Released` 상태로 안 붙음 | `Retain` 정책이라 이전 연결 기록이 남았다. PV를 지우고 다시 apply한다. |

## 05-statefulset.md

| 상황 | 설명 |
|---|---|
| `sfs-test01-1`이 `Pending` | vol03 실습에서는 **정상**이다(PV가 하나뿐). |
| `kubectl delete services --all` 후 `kubernetes` 서비스가 보임 | 기본 서비스라 자동으로 다시 생긴다. 정상. |
| `pv-sfs01`이 `Released`로 남음 | 정리 단계 `kubectl delete pv,pvc --all`을 안 했다. |

## 06-helm-ingress-controller.md

| 상황 | 설명 |
|---|---|
| `tar: nginx-ingress-controller-9.9.2.tgz: Cannot open` | 최신 차트를 받아 파일 이름이 다르다. `ls`로 실제 이름을 확인한다. 문서는 고친 명령으로 반영해 두었다(★ 변경). |
| 파드가 `ImagePullBackOff`, 이벤트에 `docker.io/bitnami/... not found` | bitnami 이미지가 `bitnamilegacy` 저장소로 옮겨졌다. 문서는 `--set`으로 반영해 두었다(★ 변경). 책 명령으로 이미 설치했다면 이전 수강생은 `helm upgrade {릴리스 이름} bitnami/nginx-ingress-controller -n mynginx -f my-values.yaml --set global.security.allowInsecureImages=true --set image.repository=bitnamilegacy/nginx-ingress-controller --set defaultBackend.image.repository=bitnamilegacy/nginx`로 해결했다. |
| `helm ls`가 비어 있음 | `--namespace mynginx`를 붙인다. |
| `cannot re-use a name that is still in use` | 같은 릴리스가 남아 있다. `helm ls -n mynginx` → `helm uninstall {이름} -n mynginx`. |

## 07-metallb.md

| 상황 | 설명 |
|---|---|
| `failed calling webhook "ipaddresspoolvalidationwebhook.metallb.io"` | 책 흐름대로 [명령 8]에서 webhook 설정을 지우고 다시 apply. |
| `no matches for kind "IPAddressPool"` | MetalLB 설치가 끝나기 전에 apply했다. `kubectl get all -n mymetallb`가 모두 Running이 된 뒤 다시. |
| EXTERNAL-IP가 계속 `<pending>` | ① my-config 미적용 ② strictARP가 false. 둘 다 확인 후 인그레스 컨트롤러 파드를 지워 다시 뜨게 한다. |
| 인그레스 컨트롤러가 10.0.2.20이 아닌 다른 IP를 받음 | 다른 LoadBalancer 서비스가 먼저 받았다. 포트 포워딩 게스트 IP를 실제 받은 IP로 맞춘다. |

## 08-ingress.md

| 상황 | 설명 |
|---|---|
| `127.0.0.1:2000/test01`이 `404 Not Found`(nginx 글자만) | 인그레스 컨트롤러까지는 왔지만 규칙이 없다. `kubectl get ingress`, `ingressClassName: nginx` 오타 확인. |
| `503 Service Temporarily Unavailable` | 서비스 이름·selector가 파드와 연결되지 않았다. `kubectl get endpoints`. |
| 아예 연결이 안 됨 | 07의 포트 포워딩(2000 → 10.0.2.20:80)과 EXTERNAL-IP를 확인한다. |
| `ADDRESS`가 비어 있음 | 1분 정도 기다린다. 접속에는 영향 없다. |

## 09-job-cronjob.md

| 상황 | 설명 |
|---|---|
| 책 화면의 프롬프트가 `~/work/k8s$` | 책의 표기 차이다. 이 문서처럼 `~/work/ch09/ex15`에서 실행하면 된다. |
| `Invalid value: "Always"` (restartPolicy) | 잡·크론잡은 `Never`나 `OnFailure`만 된다. |
| 크론잡 파드가 계속 늘어남 | 정상 동작이다. 성공 기록은 기본 3개까지만 남는다. 실습 후 꼭 지운다. |
