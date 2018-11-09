这页 wiki 将为你提供一个 Docker 整体的解决方案。


想为宿主机提供一个安全舒适的环境吗？用 Docker 很简单就可以保证不会因为某些的误操作导致宿主机的安全。

**首先拉取最新 nodejs 环境**

```bash
sudo docker pull node:latest
```

**拉取 Mcsmanager 代码**

```bash
cd /opt/ 
git clone https://github.com/suwings/mcsmanager
```

**在容器中运行**

很简单，你已经完成了环境构建，接下来只需要关联目录并且启动。将现实的 `/opt/mcsmnager/` 挂载到容器的 `/mcsm/` 目录下。

```bash
docker run -it -v /opt/mcsmanager/:/mcsm/ -p 23333:23333 node /bin/bash
```

**在容器中构建**
```bash
# 当前命令在 Docker 容器中执行
cd /mcsm/
npm install --production
```

**运行**
```bash
node app.js
```


**以后运行**

关闭程序只需要 `ctrl+c` 即可，然后 `exit` 退出容器。

**同用宿主机网络运行 (推荐，有少许安全隐患)**
```bash
docker run -d -v /opt/mcsmanager/:/mcsm/ --net="host" -w /mcsm/ node node app.js
```

只映射 `23333` 端口 前台运行 (FTP 功能不能正常使用)：
```bash
docker run -d -v /opt/mcsmanager/:/mcsm/ -p 23333:23333 -w /mcsm/ node node app.js
```

`docker ps` 即可查看目前运行的容器

`docker stop <容器ID>` 使用此命令即可正常停止软件

更多命令学习，请参阅相关教程或文档。


至此，这是一个相对于较为好的方法，可以保证你的宿主机其他文件，程序安全，影响范围只限于当前软件目录而已。
