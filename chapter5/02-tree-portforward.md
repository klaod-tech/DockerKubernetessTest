# 02. tree 설치와 포트 포워딩 (교재 5.1.3\~5.1.4)

> 막히면 [troubleshooting.md](troubleshooting.md)

## 핵심 개념
- **tree**: 폴더 구조를 나무 모양으로 보여 준다. 5장은 폴더가 많아서 자주 쓴다.
- 윈도우 브라우저에서 가상머신의 웹 서비스에 들어가려면, 1장에서 22번(SSH)을 넘겨준 것처럼 **8000번(django), 80번(Nginx)도 넘겨줘야** 한다.

| 윈도우에서 접속 | VirtualBox가 넘겨주는 곳 | 쓰는 곳 |
|---|---|---|
| `127.0.0.1:22` | 가상머신 IP `:22` | PuTTY (1장) |
| `127.0.0.1:8000` | 가상머신 IP `:8000` | django 직접 접속 (04) |
| `127.0.0.1:80` | 가상머신 IP `:80` | Nginx 경유 접속 (05\~08) |

---

## [명령 1] [server1] tree 설치

```bash
sudo apt install tree
```

## [명령 2] [server1] 확인

```bash
tree ./
```

**▼ 출력값**
```
./
└── work
    └── ch04
        └── ex01
            ├── test01.txt
            └── test02.txt

3 directories, 2 files
```

## [단계 1] [윈도우] 포트 포워딩 추가 (VirtualBox)
- VirtualBox → **도구** → **네트워크** → **NAT Networks** → `NatNetwork` 선택 → **Port Forwarding** 탭 → 오른쪽 **+**를 두 번 눌러 두 줄 추가.

| 이름 | 프로토콜 | 호스트 IP | 호스트 포트 | 게스트 IP | 게스트 포트 |
|---|---|---|---|---|---|
| (1장에서 만든 것) | TCP | | 22 | 가상머신 IP | 22 |
| Rule 2 | TCP | | 8000 | 가상머신 IP | 8000 |
| Rule 3 | TCP | | 80 | 가상머신 IP | 80 |

- 게스트 IP는 1장과 같은 **내 가상머신 IP**(`ifconfig`의 `enp0s3`, 예: `10.0.2.4`)를 넣는다.
- **적용(Apply)**.

---
다음: [03-yaml.md](03-yaml.md)
