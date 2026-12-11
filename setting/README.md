# 기본 세팅 모음 (시험 전에 미리 해 두는 부분)

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어) 3장, 8장, 9.6
> 이전: [../README.md](../README.md)

> 각 장 문서에서 **설치·환경 구성만** 뽑아 명령 위주로 이어 붙였다. 설명·출력값·오류는 오른쪽 "원본 문서" 링크에서 본다.
> 내용은 원본 문서와 같다(★ 변경 줄 포함). 원본 문서는 그대로 두었다.

## 진행 순서
| 순서 | 문서 | 내용 | 실행 위치 | 원본 문서 |
|---|---|---|---|---|
| 1 | [01-docker.md](01-docker.md) | 도커 설치, hello-world | myserver01 | [3장](../chapter3/README.md) |
| 2 | [02-k8s-node.md](02-k8s-node.md) | VM 복제, 호스트 이름, 고정 IP, hosts, 방화벽, 커널 설정, containerd, swap | VirtualBox, 모든 노드 | [8장 01\~03](../chapter8/README.md) |
| 3 | [03-k8s-cluster.md](03-k8s-cluster.md) | kubelet·kubeadm·kubectl 설치, init, calico, join | 모든 노드 → 01 → 02·03 | [8장 04\~06](../chapter8/README.md) |
| 4 | [04-k8s-addons.md](04-k8s-addons.md) | (선택) 헬름, nginx 인그레스 컨트롤러, MetalLB | myserver01 | [9장 06\~07](../chapter9/README.md) |
| 참고 | [mock-run.md](mock-run.md) | 01→04를 따라 했을 때의 예상 화면과 주의할 곳(모의 실행) | - | - |

- 1장(VM·우분투·PuTTY 설치)은 이미 되어 있다고 보고 뺐다. 처음부터라면 [1장](../chapter1/README.md)부터 한다.
- 04는 9장 중반부터 10\~12장까지 계속 쓰는 설치라서 따로 묶었다. 시험 범위에서 9.6을 직접 해야 하면 04는 건너뛴다.

## 세팅이 끝났는지 확인
| 확인 명령 (myserver01) | 기대 결과 |
|---|---|
| `docker run hello-world` | `Hello from Docker!` |
| `kubectl get nodes` | myserver01·02·03 모두 `Ready` |
| `kubectl get pods -n calico-system` | 모두 `Running` |
| `helm ls -A` (04를 했을 때) | `mynginx`, `mymetallb`에 각 1개씩 `deployed` |
| `kubectl get svc -n mynginx` (04를 했을 때) | 인그레스 컨트롤러 EXTERNAL-IP `10.0.2.20` |

## 세팅 후 VM 상태 저장 (권장)
- 세 VM을 끈 뒤 VirtualBox에서 각각 **스냅샷 찍기**(이름 예: `기본세팅완료`). 실습 중 꼬이면 스냅샷 복원으로 돌아온다.
- 끌 때는 각 노드에서 `sudo shutdown now`. 다시 켤 때는 01 → 02 → 03 순서로 켜고 1\~2분 뒤 `kubectl get nodes`.
