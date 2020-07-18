#  前言

控制面板拥有基于 http 协议的 API ，可以帮助开发人员完成很多事情，比如QQ机器人，脚本，只要能发送和接收http请求的任何方式，均可调用这些 API。

API 使用 `API Key` 来进行访问，拥有 `API Key` 后将视为拥有相应账号的全部权限，`API Key` 可以在用户管理界面看见。

- 若 `API Key` 是来自管理账号，则拥有完全的 **创建/删除/开启/关闭服务器，创建/删除用户，获取所有用户所有服务器信息与列表**等。

- 若 `API Key` 是来自普通账号，则只能**管理其拥有的服务器，只能对拥有的服务器获取信息，执行命令，开启关闭**等，

**务必将  `API Key` 妥善保管， `API Key` 将于账号密码同等重要，切勿泄露。**


# 仅管理账号可用 API

## 查看所有服务器信息

- 方式：GET
- 地址：http://127.0.0.1:23333/api/server_list/?apikey={用户API KEY}
- 例子:
```
http://127.0.0.1:23333/api/server_list/?apikey=5e72ce7f3f7240a895d973a4ff5246f1
```
- 返回:
```json
{
    "status": 200,
    "data": [
        {
            "serverName": "FristMinecraftServer",
            "data": {
                "__filename__": "./server/FristMinecraftServer.json",
                "name": "FristMinecraftServer",
                "createDate": "2019-9-12 9:36:55 PM",
                "lastDate": "2020-7-14 7:44:26 PM",
                "timeLimitDate": "",
                "ie": "GBK",
                "oe": "GBK",
                "autoRestart": false,
                "schedule": [],
                "dockerConfig": {
                    "dockerCommand": "docker run -i ${xmx} -v ${serverpath}:/mcsd/ ${ports} ${imagename} ${commande}",
                    "dockerImageName": "mcsd",
                    "dockerXmx": "",
                    "dockerPorts": "",
                    "isDocker": false
                },
                "mcpingConfig": {
                    "mcpingName": "Minecraft Server2",
                    "mcpingHost": "localhost",
                    "mcpingPort": "",
                    "mcpingMotd": ""
                },
                "addCmd": [
                    ""
                ],
                "java": "java",
                "jarName": "spigot-1.9-R0.1-SNAPSHOT-latest.jar",
                "Xmx": "",
                "Xms": "",
                "cwd": "./server/server_core/NewServer_5414000/",
                "highCommande": "",
                "run": false,
                "serverName": "FristMinecraftServer",
                "currnetPlayers": "--",
                "maxPlayers": "--"
            }
        }
    ]
}
```

## 查看所有用户信息

- 方式：GET
- 地址：http://127.0.0.1:23333/api/user_list/?apikey={用户API_KEY}
- 例子:
```
http://127.0.0.1:23333/api/user_list/?apikey=5e72ce7f3f7240a895d973a4ff5246f1
```
- 响应
```json
{
    "status": 200,
    "data": [
        {
            "username": "#master",
            "data": {
                "username": "#master",
                "lastDate": "2020-7-18 10:52:09 AM",
                "createDate": "2019-9-12 9:25:32 PM"
            }
        },
        {
            "username": "Elzzas",
            "data": {
                "username": "Elzzas",
                "lastDate": "2019-9-17 10:15:00 AM",
                "createDate": "2019-9-17 10:15:00 AM"
            }
        }
    ]
}
```


## 创建用户

- 方式：POST
- 地址：http://127.0.0.1:23333/api/create_user/?apikey={KEY}
- 参数:
```
username=TestUser
password=123456
serverlist=FristMinecraftServer Group_MainServer Group_MiniGameServer // 空格分隔
```
- 响应
```json
{"status":200}
```

##  创建服务器

- 方式：POST
- 地址：http://127.0.0.1:23333/api/create_server/?apikey={KEY}
- 参数:
```
serverName=TestServer001 //必填
java=java //选填
jarName=Server.jar //选填
Xmx=2048 //选填
Xms=1024 //选填
ie=utf-8 //选填
oe=utf-8 //选填
timeLimitDate=2020/8/1
cwd=<默认标准位置>  //可以写成绝对或相对路径
highCommande=cmd.exe //选填
```
- 响应
```json
{"status":200}
```

##  删除用户
- 方式: GET
- 地址: http://127.0.0.1:23333/api/delete_user/{用户名}?apikey={KEY}
- 列子:
```
http://127.0.0.1:23333/api/delete_user/TestUser?apikey=7c5b8edf73b440a5823886eaee4604cd
```

##  删除服务器
- 方式: GET
- 地址: http://127.0.0.1:23333/api/delete_server/{服务器名}?apikey={KEY}
- 列子:
```
http://127.0.0.1:23333/api/delete_server/TestServer001?apikey=5e72ce7f3f7240a895d973a4ff5246f1
```





正在编写...


