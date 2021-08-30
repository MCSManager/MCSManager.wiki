此篇文章我们将告知您如何检查主机的环境。

<br />


### 为什么需要检查本地环境？

`Minecraft 1.17` 以下版本需要 `java 8` 运行时环境，`1.17` 以上版本则直接升级到了 `Java 16` 运行时环境，两者版本跨度极大且并不完全兼容低版本，因而导致 `1.17` 以下版本的 `Minecraft` 服务端软件是无法运行在 `Java 16` 运行时环境的，所以您在架设您自己的服务端之前，需要先检查是否拥有对应的运行环境。


### 运行指令

运行 `java -version` 即可获取您当前的 `Java` 版本。

列如：
```
C:\Users\Suwings>java -version
java version "1.8.0_271" 
Java(TM) SE Runtime Environment (build 1.8.0_271-b09)
Java HotSpot(TM) 64-Bit Server VM (build 25.271-b09, mixed mode)
```

此处的 `java version "1.8.0_271` 即代表 Java 8 运行时环境。



### 指令不存在


如果您执行命令显示`没有找到命令`，`command not found` 或 `java -version is not recognized as an internal or external command` 则代表您没有安装 Java 运行环境。

前往这里进行下载：

- Java 8: https://www.java.com/zh-CN/download/
- Java 16 (Oracle): https://www.oracle.com/java/technologies/javase-jdk16-downloads.html
- Java 16 (OpenJDK): https://jdk.java.net/16/


