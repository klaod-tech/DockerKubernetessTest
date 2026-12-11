# 08. 바인드 마운트 (교재 4.4)

> 막히면 [troubleshooting.md](troubleshooting.md)
> 터미널 1·2를 쓴다.

## 핵심 개념
- **바인드 마운트**: 호스트의 **내가 정한 폴더**를 컨테이너 폴더에 그대로 연결한다.
- 한쪽에서 파일을 만들거나 지우면 다른 쪽에서도 바로 보인다. 같은 폴더를 두 곳에서 보는 것이다.
- 볼륨은 도커가 위치를 정하고, 바인드 마운트는 내가 위치를 정한다.

---

## [명령 1] [server1] 실습 폴더로 이동 (터미널 1, 호스트)

```bash
ls
cd work/ch04/ex01/
ls
pwd
```

**▼ 출력값 (마지막 두 줄)**
```
test01.txt  test02.txt
/home/eevee/work/ch04/ex01
```
- `pwd` 결과를 [명령 2]의 `source=`에 쓴다.

## [명령 2] [server1] 바인드 마운트로 postgres 실행 (터미널 1)

```bash
docker container run -e POSTGRES_PASSWORD=mysecretpassword --mount type=bind,source=/home/eevee/work/ch04/ex01,target=/work -d postgres
docker container ls
```

- `type=bind`: 바인드 마운트. `source`: 호스트 폴더(절대 경로). `target`: 컨테이너 안 경로.

## [명령 3] [server1] 컨테이너에서 폴더 만들기 (터미널 1)

```bash
docker container exec -it {postgres 컨테이너 ID} /bin/bash
ls
cd work/
ls
mkdir test_dir
ls
```

- 컨테이너의 `/work`에 호스트 파일 `test01.txt`, `test02.txt`가 보인다.
- `test_dir`을 만든다.

## [명령 4] [server1] 호스트에서 확인하고 지우기 (터미널 2, 호스트)

```bash
cd ~/work/ch04/ex01/
ls
rm -rf test_dir
ls
```

- 컨테이너에서 만든 `test_dir`이 호스트에서도 보인다. 호스트에서 지운다.
- `rm -rf`: 폴더를 안의 내용까지 통째로 지운다. 되돌릴 수 없으니 이름을 확인하고 쓴다.
- `cd ~/work/ch04/ex01/`: `~`로 시작해 터미널 2가 어디에 있든 실습 폴더로 간다.

## [명령 5] [server1] 컨테이너에서 사라졌는지 확인 (터미널 1, 컨테이너 안 `/work`)

```bash
ls
exit
```

- `test_dir`이 없다. 호스트에서 지운 것이 바로 반영된다.

## [명령 6] [server1] 정리 (터미널 1, 호스트)

```bash
docker container ls
docker container stop {postgres 컨테이너 ID}
```

---
다음: [09-tmpfs.md](09-tmpfs.md)
