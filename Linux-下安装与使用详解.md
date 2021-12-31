安装面板并运行
-----

```bash 
# 切换到安装目录，没有此目录请执行 mkdir /opt/
cd /opt/
# 下载运行环境
wget https://npm.taobao.org/mirrors/node/v12.16.1/node-v12.16.1-linux-x64.tar.gz
# 解压文件
tar -zxvf node-v12.16.1-linux-x64.tar.gz
# 链接程序到环境变量中
ln -s /opt/node-v12.16.1-linux-x64/bin/node /usr/bin/node
ln -s /opt/node-v12.16.1-linux-x64/bin/npm /usr/bin/npm
# 克隆仓库(若没有 git，请安装它，如 apt install -y git)
git clone https://gitee.com/Suwingser/MCSManager.git
# 进入目录
cd mcsmanager/
# 安装依赖库
npm install
# 启动面板
npm start 
# 关闭面板使用 Ctrl+C 快捷键即可
```


安装JAVA环境
-----
```
# 如何获取JDK安装包?

进入JAVA官网,注册登录后下载

https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html

选择你需要的版本 在这里我们选择 Linux x64 Compressed Archive ,请根据自己的架构选择版本
本文档创建时的版本: jdk-8u251-linux-x64.tar.gz
请下载后自行上传到 root 目录或者 用户目录
请注意!!!请根据自己下载的版本修改下面相关命令中的版本
比如 8u251 这一段 请修改为自己上传的版本的数字
修改的内容包括 解压文件 设置环境变量  软链接程序到环境变量中 这几项

# 切换到用户目录
cd ~
# 创建安装目录
mkdir /usr/local/java/
# 解压当前目录下的JDK压缩文件
tar -zxvf jdk-8u251-linux-x64.tar.gz -C /usr/local/java/
# 设置环境变量(安装 VIM 输入 yum -y install vim)
vim /etc/profile
# 在末尾添加对应变量
滚动光标到末尾 按下 键盘上的 INS 键,切换至插入模式
输入这几串内容后 按下 Shift + ; 输入 wq 并回车保存

export JAVA_HOME=/usr/local/java/jdk1.8.0_251
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH

# 应用修改后的环境变量
source /etc/profile
# 软链接程序到环境变量中
ln -s /usr/local/java/jdk1.8.0_251/bin/java /usr/bin/java
# 测试是否安装正常，显示 java version "1.8.0_251" 则为正常
java -version


```


使用 Screen 保持后台运行（方案一）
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


注册系统服务（方案二）
------
如果您认为使用 Screen 管理不妥，可以采用 Systemctl 来进行管理，让MCSM注册成系统服务即可。

详情：[https://github.com/Suwings/MCSManager/wiki/%E4%BD%BF%E7%94%A8-systemctl-%E7%AE%A1%E7%90%86%E9%9D%A2%E6%9D%BF](https://github.com/Suwings/MCSManager/wiki/%E4%BD%BF%E7%94%A8-systemctl-%E7%AE%A1%E7%90%86%E9%9D%A2%E6%9D%BF)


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

