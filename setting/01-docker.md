# 01. 도커 기본 세팅 (교재 3장)

> 설명·출력값: [../chapter3/README.md](../chapter3/README.md) / 막히면 [../chapter3/troubleshooting.md](../chapter3/troubleshooting.md)
> myserver01에 PuTTY로 접속한 상태에서 진행한다.

## [명령 1] 저장소 준비 (3.1)

```bash
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg lsb-release
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
cat /etc/apt/sources.list.d/docker.list
```

- 마지막 줄 결과가 `deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu jammy stable`이면 된다.

## [명령 2] 도커 설치 (3.2)

```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl status docker
sudo usermod -aG docker $USER
exit
```

- `status`에서 `active (running)` 확인 후 `q`.
- `exit`로 PuTTY를 닫고 **다시 접속**해야 `sudo` 없이 `docker`를 쓸 수 있다. `groups`에 `docker`가 보이면 된다.

## [명령 3] 확인 (3.3)

```bash
docker version
docker run hello-world
```

- `Hello from Docker!`가 나오면 도커 세팅 끝.

---
다음: [02-k8s-node.md](02-k8s-node.md)
