# 8장 모의 실행 기록

8장 내용은 [../setting/mock-run.md](../setting/mock-run.md)의 2·3단계와 같다. 그 기록을 본다.

| 문서 | 판정 | 주의 |
|---|---|---|
| 01-clone-vm | 통과 | 세 VM 메모리 합계 |
| 02-network | 통과 | 호스트 이름 변경 직후 `unable to resolve host` 경고, netplan 파일 이름 |
| 03-kernel-containerd-swap | 통과 | containerd 2.x면 설정 섹션 이름이 다름 |
| 04-install-k8s | 통과 | |
| 05-master-node | 통과 | pause 이미지 버전 경고 무시, calico 429 |
| 06-worker-node | 통과 | |
| 07-remove | 실행하지 않음 | |
