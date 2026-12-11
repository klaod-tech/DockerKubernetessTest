# 07. 쿠버네티스 삭제 방법 (교재 8.2.5) — 참고용, 실행 금지

> 막히면 [troubleshooting.md](troubleshooting.md)

> **이 명령을 실행하면 지금까지 만든 클러스터를 다시 만들어야 한다.** 9장 이후 실습을 위해 실행하지 않는다. 설치를 처음부터 다시 해야 할 때만 참고한다.

## [명령 1] (실행 금지) 패키지·설정 삭제

```bash
sudo apt-get purge kubeadm kubectl kubelet
sudo apt-get autoremove
sudo rm -rf ~/.kube
```

- `purge`: 프로그램과 설정 파일을 함께 지운다.
- `autoremove`: 같이 깔렸다가 더 이상 쓰지 않는 패키지를 지운다.
- `rm -rf ~/.kube`: kubectl 접속 정보 폴더를 지운다.

---
다음: [../chapter9/README.md](../chapter9/README.md)
