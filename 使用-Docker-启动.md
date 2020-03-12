## 注意事项(重要)

> 目前 MCSManager 已经不再推荐此 wiki 提供的方案，MCSManager 已经内置 Docker 实现，如想体验完整良好的体验，请直接下载软件即可享受到 Docker 带来的方便和安全。

> 相关使用教程在 MCSManager 中内部有相关链接。


<br >
<br >
<br >

以下是 wiki 原文，内容依然有效。

## Docker 简单方案

想为宿主机提供一个安全舒适的环境吗？用 Docker 很简单就可以保证不会因为某些的误操作导致宿主机的安全。

**编写 Dockerfile 文件**

```dockerfile
FROM node:latest
RUN mkdir -p /opt/mcsm
RUN apt-get update && apt-get install openjdk-8-jdk -y
WORKDIR /opt/mcsm
```

构建。这需要一段时间。
```bash
docker build -t mcsm_docker .
```

**拉取 Mcsmanager 代码**

```bash
cd /opt/
git clone https://github.com/suwings/mcsmanager
```

**在容器中初次环境配置**

很简单，接下来只需要关联目录并且启动。将现实的 `/opt/mcsmnager/` 挂载到容器的 `/mcsm/` 目录下。

```bash
docker run -it -v /opt/mcsmanager/:/opt/mcsm/ --net="host" mcsm_docker /bin/bash
npm install --production
node app.js
```

- 关闭程序只需要 `ctrl+c` 即可，然后 `exit` 退出容器。

<br />

### 下次运行命令

**使用宿主机网络运行 (推荐此方法，有少许网络安全隐患)**
```bash
docker run -d -v /opt/mcsmanager/:/opt/mcsm/ --net="host" mcsm_docker node app.js
```

**只暴露 `23333` 端口运行 (安全，但 FTP 功能不能正常使用)**
```bash
docker run -d -v /opt/mcsmanager/:/opt/mcsm/ -p 23333:23333 mcsm_docker node app.js
```

`docker ps` 即可查看目前运行的容器

`docker stop <容器ID>` 使用此命令即可正常停止软件

更多命令学习，请参阅相关教程或文档。

**至此，这是一个相对于较为好的方法，可以保证你的宿主机其他文件，程序安全，影响范围只限于当前软件目录而已。**

<br />
<br />

## 使用 Docker-compose 

**这是一个可选方案，不一定每个人都需要。**

使用 `docker-compose` 进行部署，提供一个可用的 `docker-compose.yml`

```
version: "3"
services:

 app:
  image: mcsmanager
  volumes:
   - ./server:/opt/MCSManager/server
   - ./users:/opt/MCSManager/users
  ports:
   - "86:23333"
   - "25565:25565"
   - "25566:25566"
  restart: always
  privileged: true
```

这个docker-compose.yml在部署前需要先在本地build上面的Dockerfile，tag为mcsmanager:latest，其中latest可省略。
感谢 @XiLingHost 提供 docker-compose 相关资料。
