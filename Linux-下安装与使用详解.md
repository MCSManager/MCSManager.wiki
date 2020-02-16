安装面板并运行
-----
> 如果前面做过请不要再直接跳过这里，否则会有问题。

```bash
# 安装 Node 版本控制工具(若没有 wget，请安装它)
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash

# 请关闭终端重新打开或重新连接终端 再依次执行以下命令（重要！）

# 重新打开后：项目支持 8.0.0 版本以上
nvm install 11.0.0
#使用这个版本
nvm use 11.0.0
# 克隆仓库(若没有 git，请安装它)
git clone https://github.com/suwings/mcsmanager.git
# 进入目录
cd mcsmanager/
# 安装依赖库
npm install
# 启动面板
npm start 
# 或 node app.js
```
> 执行第一行命令没有反应或失败？尝试搜索你的系统型号，并且了解相应的node环境安装方法。

保持后台运行
------
先`Ctrl+C`关闭面板，我们使用 screen 软件来让面板保持后台运行。

```bash
yum install screen # (Centos)
apt install screen # (Ubuntu)
# 创建一个名为 mcsm 的窗口
screen -S mcsm
# 在此新终端窗口内启动面板
npm start 
# 或 node app.js
```
直接断开终端连接即可，面板将保持后台运行。

**若要重新控制，请输入命令即可：**
```bash
screen -r mcsm
```


端口开放
------
面板需要 23333（主功能） 端口与 20010 - 20200（FTP功能）端口区间。

如果你使用阿里云，腾讯云或者服务商，**请进入控制台到防火墙安全组策略，放行以上端口**。

如果依然无法访问，请关闭系统自带防火墙：

```bash
# 关闭防火墙，依次执行
systemctl stop firewalld.service
service iptables stop
```

**其他太过复杂操作本教程不提供，请读者有想法的自己搜索。**

<br />

现在，访问 http://你的ip:23333/ 即可进入面板。
- 默认账号：#master
- 默认密码: 123456
- 请及时修改密码。

