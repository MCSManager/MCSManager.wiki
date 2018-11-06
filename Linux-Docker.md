这页 wiki 将为你提供一个 Docker 整体的解决方案。

仅供参考。

但是遗憾的是，目前我们还没有提供单个端之间的 Docker 虚拟化，但是你可以为所有搭建一个整体化的虚拟化容器，这样可以保障你的宿主机安全，但是各个服务端之间依然还是不完全安全的，你出租给某人整个面板时可以考虑此方案。

> 部分代码引用自: @XiLingHost

你可以这样编写 `Dockerfile` 文件:
```Dockerfile
FROM node:latest
RUN apt-get update && apt-get install openjdk-8-jdk -y
WORKDIR /opt
RUN git clone https://github.com/Suwings/MCSManager.git
WORKDIR /opt/MCSManager
RUN npm install --production
EXPOSE 23333
EXPOSE 20010
EXPOSE 20011
EXPOSE 10021
CMD npm start
```
我们需要四个基本端口，分别对应： 
- 控制面板监听端口（23333）
- FTP被动端口1（20010）
- FTP被动端口2（20011）
- FTP基本端口（10021）

> 这样设置并没有办法完全保证 FTP 正常运行，因为 FTP 需要 20010 - 20100 （可修改）端口范围。

> 当然你可以完全禁用 FTP 传输，我们依然提供在线文件传输，只是可能不太方便。

<br>


**运行容器**

运行的时候用 -p 来添加端口映射即可，这个需要映射的端口是你的 Minecraft 服务端的端口。


**docker-compose**

另外建议使用 `docker-compose` 进行部署，提供一个可用的 `docker-compose.yml`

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
感谢 @XiLingHost 提供相关资料。


