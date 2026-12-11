# 07. 초기 설정하기 (교재 1.7)

> 막히면 [troubleshooting.md](troubleshooting.md)
> PuTTY로 접속한 상태(`eevee@myserver01:~$`)에서 진행한다.

## 핵심 개념
- 앞으로 모든 실습 파일은 홈 폴더 아래 **`~/work`** 에 장별(`ch04`, `ch05`, ...)로 모은다. 공식 예제 저장소도 같은 구조(`work/chNN/exNN`)이다.

---

## [명령 1] [server1] 작업 폴더 만들기

```bash
mkdir work
```

- `mkdir work`: 지금 위치(홈 폴더 `~`)에 `work` 폴더를 만든다.

## [명령 2] [server1] 확인

```bash
ls
```

- `ls`: 지금 위치의 파일·폴더 목록을 보여 준다.

**▼ 출력값**
```
work
```

---
다음: [08-vim-linux.md](08-vim-linux.md)
