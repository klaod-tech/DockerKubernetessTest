# 8장: 쿠버네티스 실습 환경 구축

> 참고 교재: 한 권으로 배우는 도커 & 쿠버네티스 (장철원, 한빛미디어), 8장
> 범위: **가상머신 3대(마스터 1 + 워커 2) 준비 → 사전 설정 → kubeadm으로 클러스터 구성**
> 이전: [../chapter7/README.md](../chapter7/README.md) / 다음: [../chapter9/README.md](../chapter9/README.md)

> ✅ 이 PC는 8장 환경이 이미 구축되어 있다(`../setting/`). 01\~06은 **확인 명령만** 남겼고, 07(삭제)은 실행하지 않는다.
> 각 명령 제목 옆의 `[server1]` 등은 **어느 PuTTY 창에서 실행하는지**를 뜻한다.
> `myserver02`, `myserver03`은 VirtualBox 창에서 직접 로그인하거나, `myserver01`에서 `ssh myserver02`로 들어간다(02 문서 이후).

## 서버 구성 (이 문서 전체에서 쓰는 값)
| VM 이름 | 호스트 이름 | IP | 역할 |
|---|---|---|---|
| ubuntu-server01 | myserver01 | 10.0.2.4 | 마스터 노드(컨트롤 플레인) |
| ubuntu-server02 | myserver02 | 10.0.2.5 | 워커 노드 |
| ubuntu-server03 | myserver03 | 10.0.2.6 | 워커 노드 |

## 진행 순서
| 순서 | 문서 | 내용 | 실행 위치 | 교재 |
|---|---|---|---|---|
| 1 | [01-clone-vm.md](01-clone-vm.md) | VM 복제, 호스트 이름 변경 | VirtualBox, 02·03 | 8.1.1\~8.1.2 |
| 2 | [02-network.md](02-network.md) | 고정 IP, hosts 파일, 방화벽 끄기 | 모든 노드 | 8.1.3\~8.1.5 |
| 3 | [03-kernel-containerd-swap.md](03-kernel-containerd-swap.md) | 커널 모듈·sysctl, containerd 설정, swap 끄기 | 모든 노드 | 8.1.6\~8.1.8 |
| 4 | [04-install-k8s.md](04-install-k8s.md) | kubelet·kubeadm·kubectl 설치 | 모든 노드 | 8.2.1 |
| 5 | [05-master-node.md](05-master-node.md) | kubeadm init, calico 설치 | 01 | 8.2.2 |
| 6 | [06-worker-node.md](06-worker-node.md) | kubeadm join, hello-world 파드 | 02·03 → 01 | 8.2.3\~8.2.4 |
| 7 | [07-remove.md](07-remove.md) | 쿠버네티스 삭제 방법(참고용, 실행 금지) | - | 8.2.5 |
| - | [troubleshooting.md](troubleshooting.md) | 문서별 오류와 주의사항 | | |
| - | [mock-run.md](mock-run.md) | 모의 실행 기록(예상 화면, 실제로 돌려 본 부분) |  |  |

## 커밋 지점
| 시점(문서) | 확인할 결과 | 커밋 메시지 예시 |
|---|---|---|
| 03 끝 | 세 노드 모두 `free -h`의 Swap이 0 | `8장 노드 사전 설정` |
| 06 끝 | `kubectl get nodes`에 3대 모두 `Ready` | `8장 쿠버네티스 클러스터 구성` |

## 만들지 않은 절
| 절 | 이유 |
|---|---|
| 8.2.5 쿠버네티스 삭제 | 명령만 정리하고 실행하지 않는다(클러스터가 지워진다). |

---
다음: [../chapter9/README.md](../chapter9/README.md)
