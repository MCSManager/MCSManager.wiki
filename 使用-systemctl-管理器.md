
这页Wiki将告诉您如何使用 systemctl 管理 MCSManager 程序。


* systemctl 管理 MC 面板

```
启动 mc 面板
systemctl start mc
关闭 mc 面板
systemctl stop mc
开机自启动 mc 面板
systemctl enable mc 
重启 mc 面板
systemctl restart mc
查看状态
systemctl status mc
```


* mc.service

```
[Unit]
Description=node simple server

[Service]
ExecStart=/usr/local/node/bin/node /home/foo/MCSManager/app.js
Restart=always
Environment=PATH=/usr/bin:/usr/local/bin:/usr/local/node/bin
Environment=NODE_ENV=production
WorkingDirectory=/home/foo/MCSManager/

[Install]
WantedBy=multi-user.target
```


理论上 debian、centos 和 ubuntu  适用。

感谢 @TelDragon 提供。