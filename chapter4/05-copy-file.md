# 05. 호스트와 컨테이너 사이 파일 복사 (교재 4.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 공식 예제: `work/ch04/ex01/test01.txt`, `test02.txt`

## 핵심 개념
- `docker container cp 보낼곳 받을곳`: 호스트 ↔ 컨테이너 사이에 파일을 복사한다. 컨테이너 쪽은 `컨테이너ID:경로`로 쓴다.
- `docker cp`는 `docker container cp`의 줄임말이다.

---

## [명령 1] [server1] 실습 폴더 만들기 (터미널 1, 호스트)

```bash
cd work/
mkdir ch04
ls
cd ch04/
mkdir ex01
ls
cd ex01/
```

- `~/work/ch04/ex01` 폴더를 만들고 들어간다. 앞으로 장·실습마다 이렇게 폴더를 나눈다.

## [파일] [server1] \~/work/ch04/ex01/test01.txt

```bash
vim test01.txt
```

```text
Hello, I am Cheolwon.
```

- `i` → 위 한 줄 입력 → `ESC` → `:wq`.

## [명령 2] [server1] 파일 확인 (터미널 1, 호스트)

```bash
cat test01.txt
pwd
```

**▼ 출력값**
```
Hello, I am Cheolwon.
/home/eevee/work/ch04/ex01
```

## [명령 3] [server1] ubuntu 컨테이너 들어가기 (터미널 1)

```bash
docker container run -it ubuntu
ls
cd home/
ls
```

- 컨테이너의 `/home`은 비어 있다.

## [명령 4] [server1] 호스트 → 컨테이너 복사 (터미널 2, 호스트)

```bash
cd ~/work/ch04/ex01/
docker container ls
docker container cp ./test01.txt {ubuntu 컨테이너 ID}:/home
```

- `cd ~/work/ch04/ex01/`: 터미널 2를 실습 폴더로 옮긴다. `~`는 홈 폴더라서 어디에 있든 이동된다.
- `./test01.txt`: **지금 폴더**의 test01.txt.
- `{ID}:/home`: 컨테이너의 `/home` 폴더로 보낸다.

**▼ 출력값**
```
Successfully copied 2.05kB to 67f64db65b10:/home
```

## [명령 5] [server1] 컨테이너에서 확인하고 복사본 만들기 (터미널 1, 컨테이너 안 `/home`)

```bash
ls
cat test01.txt
ls
cp test01.txt test02.txt
ls
pwd
ls
```

- `cp A B`: 컨테이너 안에서 A를 B라는 이름으로 복사한다.

**▼ 출력값 (마지막 부분)**
```
test01.txt  test02.txt
/home
test01.txt  test02.txt
```

## [명령 6] [server1] 컨테이너 → 호스트 복사 (터미널 2, 호스트)

```bash
docker cp {ubuntu 컨테이너 ID}:/home/test02.txt /home/eevee/work/ch04/ex01
ls
cat test02.txt
```

- 컨테이너의 `/home/test02.txt`를 호스트의 실습 폴더로 가져온다.

**▼ 출력값**
```
Successfully copied 2.05kB to /home/eevee/work/ch04/ex01
test01.txt  test02.txt
Hello, I am Cheolwon.
```

## [명령 7] [server1] 컨테이너에서 나오기 (터미널 1)

```bash
exit
```

---
다음: [06-postgres.md](06-postgres.md)
