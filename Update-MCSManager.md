### Windows

前往官网下载最新发行版压缩包，手动分离 web 与 daemon 目录，覆盖您的 web 与 daemon 目录即可。如果有多个节点，则需要覆盖所有 daemon 节点目录。

<br />

### Linux

如果您采用一键脚本更新，那么将天然支持 git 自动更新，前往 `/opt/mcsmanager/web` 和 `/opt/mcsmanager/daemon` 分别执行 git 拉取命令即可。

```bash
systemctl stop mcsm-{web,daemon}
cd /opt/mcsmanager/web
git pull
cd /opt/mcsmanager/daemon
git pull
systemctl start mcsm-{web,daemon}
```

如果您采用手动自定义安装，则需要手动进入两个目录中，执行 `git pull` 命令即可。

如果有多个节点，则需要覆盖所有 daemon 节点目录。