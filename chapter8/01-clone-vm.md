# 01. VM 복제와 호스트 이름 변경 (교재 8.1.1\~8.1.2)

> 막히면 [troubleshooting.md](troubleshooting.md)

## 핵심 개념
- 1장에서 만든 `ubuntu-server01`을 **그대로 복사**해서 워커 노드 2대를 만든다. 도커·사용자 계정 설정이 함께 복사된다.
- 복사본은 호스트 이름이 모두 `myserver01`이라서 각각 `myserver02`, `myserver03`으로 바꾼다.

---

## [단계 1] ubuntu-server01 끄기
- PuTTY에서 `sudo shutdown now`로 끄거나 VirtualBox에서 전원을 끈다. 켜진 상태로는 복제가 안 된다.

## [단계 2] 복제 창 열기
- VirtualBox 왼쪽 목록에서 `ubuntu-server01` 오른쪽 클릭 → **복제**.

## [단계 3] 복제 설정
| 항목 | 입력·선택 |
|---|---|
| 이름 | `ubuntu-server02` |
| MAC 주소 정책 | **모든 네트워크 어댑터의 새 MAC 주소 생성** |
| 복제 방식 | **완전한 복제** |

- MAC 주소를 새로 만들지 않으면 세 VM이 같은 주소를 써서 네트워크가 꼬인다.

## [단계 4] 한 번 더 복제
- [단계 2]\~[단계 3]을 반복해서 `ubuntu-server03`을 만든다.

## [단계 5] 세 VM 모두 켜기
- 목록에 `ubuntu-server01`, `02`, `03`이 보이면 모두 시작한다.

---

## [명령 1] [02] 호스트 이름 바꾸기
VirtualBox의 `ubuntu-server02` 창에서 `eevee`로 로그인한 뒤 실행한다.

```bash
sudo hostnamectl set-hostname myserver02
cat /etc/hostname
sudo reboot now
```

- `hostnamectl set-hostname`: 이 컴퓨터의 이름을 바꾼다.
- `cat /etc/hostname`: 바뀐 이름이 저장되었는지 확인한다.
- `reboot now`: 다시 켜야 프롬프트(`eevee@myserver02`)에 반영된다.

**▼ 출력값**
```text
myserver02
```

## [명령 2] [03] 호스트 이름 바꾸기
`ubuntu-server03` 창에서 실행한다.

```bash
sudo hostnamectl set-hostname myserver03
cat /etc/hostname
sudo reboot now
```

**▼ 출력값**
```text
myserver03
```

---
다음: [02-network.md](02-network.md)
