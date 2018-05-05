这页Wiki是说明如何在Linux下安装和使用MCSM. 
# CentOS/RedHat系
## 安装准备环境
``` bash 
 yum -y install git
 yum -y install nano
```
因为 `yum` 源的nodejs太老了，这里选择编译安装
[Node.js官网](https://nodejs.org)
``` bash
 yum -y groupinstall "Development Tools"
 yum -y install wget
 wget https://nodejs.org/dist/v8.11.1/node-v8.11.1.tar.gz #截至发布时，nodejs最新稳定版是8.11.1 你可以去nodejs官网下最新的
 tar zxvf node-v8.11.1.tar.gz
 cd node-v8.11.1.tar.gz
 ./configure
 make && make install
```
因为是编译安装，耗时长短因配置而异

## 克隆代码
``` bash
 git clone https://github.com/Suwings/MCSManager.git
```

## 安装依赖
``` bash
 cd MCSManager
 npm install --production
 node app.js #或 npm start
```
## 放行端口
如果遇到了无法打开端口的问题，大概是因为 `iptables` 或者 `firewall` 没放行端口。这里说一下`iptables`如何放行端口(窝不会用firewall)
``` bash
 nano /etc/sysconfig/iptables
```
编辑iptables规则
添加` -A INPUT -p udp -m state --state NEW -m udp --dport 端口号 -j ACCEPT `
`Ctrl + x` 保存后
``` bash
service iptables restart
```
即可

# 后台持续运行
在执行 ` npm start ` 后，若关闭ssh，则程序也会关闭。为了保持后台常驻，这里提供一个解决方案(可用方案或许不止这一个)
## 使用Screen
首先安装 `screen`
``` bash
 yum -y install screen
```
创建一个名为 `MCSM` 的 `screen`
``` bash
 screen -S MCSM
```
在这个screen里执行的程序，在断开程序后也不会被关闭。但若重启服务器，screen 会被关闭。需要重新手动开启。
若日后需要查看命令台的输出，可以输入如下指令进入screen
``` bash
 screen -R MCSM
```