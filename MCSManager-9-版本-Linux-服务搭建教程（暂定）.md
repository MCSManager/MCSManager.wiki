# MCSM Systemd 服务

这篇文章不会提到

- 如何下载 MCSM
- 如何安装 NodeJS

并且假设以下环境,请根据自己的真实情况作出修改

- MCSM Web 位于 `/opt/mcsm-9/web`
- MCSM Daemon 位于 `/opt/mcsm-9/daemon`
- NodeJS 位于 `/usr/bin/node`
- Web 的 Unit 位于 `/etc/systemd/system/mcsm-web.service`
- Daemon 的 Unit 位于 `/etc/systemd/system/mcsm-daemon.service`

首先我们来看看 Web 服务如何部署

```ini
# /etc/systemd/system/mcsm-web.service
[Unit]
# 描述,无所谓
Description=MCSM 9 Web

[Service]
WorkingDirectory=/opt/mcsm-9/web
ExecStart=/usr/bin/node app.js

[Install]
WantedBy=multiuser.target
```

为什么我们没有跟着 `app.js` 的完整路径呢  
因为此时已经通过 `WorkingDirectory` 指定了工作目录,不再需要跟随完整路径了  
这个时候就相当于在 `/opt/mcsm-9/web` 中直接执行下列命令

```bash
/usr/bin/node app.js
```

所以同理,守护进程也是类似的部署方式

```ini
# /etc/systemd/system/mcsm-daemon.service
[Unit]
Description=MCSM 9 Daemon

[Service]
WorkingDirectory=/opt/mcsm-9/daemon
ExecStart=/usr/bin/node app.js

[Install]
WantedBy=multiuser.target
```

当两个 Unit 文件写好以后,我们需要重新载入变更

```bash
systemctl daemon-reload
```

再开启服务

```bash
systemctl enable mcsm-web.service --now
systemctl enable mcsm-daemon.service --now
```

## DLC

### Shell 数组语法

通过使用数组语法同时操纵多个服务  
这次以同时重启 web 和 daemon 为例演示一下如何使用数组语法

```bash
systemctl restart mcsm-{daemon,web}.service
# 效果等同于
systemctl restart mcsm-daemon.service mcsm-web.service
```

需要注意的是,数组语法其实  
**是**

- 产生多个参数

**而不是**

- 多次执行命令

所以他不适用于不接受多个参数的场景

### 免 root 管理服务

可以利用 Systemd 的用户套接字来做到非 root 用户管理服务  
与系统级 Systemd 服务相比,用户级别的服务

- 配置位于 `$HOME/.config/systemd`
- 调用时需要加上 `--user`

所以我们把 Unit 文件放到 `$HOME/.config/systemd/user` 之后  
应该这样管理服务

```bash
systemctl --user restart mcsm-{daemon,web}.service
```

就相当于多了个参数,其他的不变
