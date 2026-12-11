# 08. vim에서 리눅스 기초 명령어 사용하기 (교재 1.8)

> 막히면 [troubleshooting.md](troubleshooting.md)
> PuTTY로 접속한 상태(`eevee@myserver01:~$`)에서 진행한다.

## 핵심 개념
- **vim**: 터미널용 텍스트 편집기이다. 5장부터 Dockerfile·설정 파일을 vim으로 만든다.
- vim에는 모드가 있다.

| 모드 | 들어가는 키 | 하는 일 |
|---|---|---|
| NORMAL | `ESC` | 이동·명령 대기 (vim을 열면 처음 상태) |
| INSERT | `i` | 글자 입력 |
| 명령 줄 | NORMAL에서 `:` (Shift + ;) | 저장 `:w`, 종료 `:q`, 저장 후 종료 `:wq`, 저장 안 하고 강제 종료 `:q!` |

---

## [명령 1] [server1] 파일 만들어 편집하기

```bash
vim example.txt
```

- `vim example.txt`: `example.txt`를 연다(없으면 새로 만든다). 처음에는 NORMAL 모드이다.

## [단계 1] [server1] 입력하고 저장
- `i`를 눌러 INSERT 모드로 바꾼다(왼쪽 아래 `-- INSERT --` 표시).
- 아무 내용이나 입력한다(예: `hello docker`).
- `ESC`로 NORMAL 모드 → `:`(Shift + ;) → `wq` → Enter. 저장하고 나온다.
- 꼬였으면 `ESC` → `:q!` → Enter로 저장하지 않고 나온 뒤 다시 한다.

## [명령 2] [server1] 파일을 work 폴더로 옮기기

```bash
mv example.txt work
```

- `mv 파일 폴더`: 파일을 폴더 안으로 옮긴다. 이름을 바꿀 때도 `mv`를 쓴다.

## [명령 3] [server1] 폴더로 이동해서 확인

```bash
cd work/
ls
```

- `cd work/`: `work` 폴더로 들어간다. 프롬프트가 `~/work$`로 바뀐다.
- `ls`: 옮긴 파일이 있는지 본다.

**▼ 출력값**
```
example.txt
```

## [명령 4] [server1] 파일 지우기

```bash
rm example.txt
ls
```

- `rm example.txt`: 파일을 지운다. **휴지통 없이 바로 지워진다.**
- `ls`: 아무것도 출력되지 않으면 지워진 것이다.

---
다음: [../chapter2/README.md](../chapter2/README.md)
