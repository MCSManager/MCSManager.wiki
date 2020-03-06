本wiki最后修改与 2020/3/6

这里将告知你如何配置 宝塔面板 MCSM面板 Nginx反代，来达到反向代理并且使用HTTPS进行访问.

===== 相关的 Issues =====

https://github.com/Suwings/MCSManager/issues/146


===== 哪些需要代理 =====

面板需要一个 Websocket 链接，一个 http 链接。所以你需要将此两个协议均代理。


===== MCSM面板配置（当前面板版本 8.6.7）=====

面板默认端口是 `23333`，无需修改。

进入 `public/common/URL.js` 文件，可以看见以下内容：
```javascript
// 如果只是进行反代,不需要HTTPS访问的,请无视这个修改
// 如果你想要使用HTTPS进行访问请修改以下内容
// 将ws://和 http:// 修改为 wss:// 和 https：//
MCSERVER.WS_PROTOCOL = 'ws://';
MCSERVER.HTTP_PROTOCOL = 'http://';

MCSERVER.URL = function (url, protocol) {
	var _protocol = protocol || MCSERVER.HTTP_PROTOCOL;
	var hostName = window.location.host;
	var openURL = hostName + '/' + url;
	return _protocol + openURL;
};
```

*注意*
修改为 wss:// 和 https：// 后,本地将无法通过IP连接至面板,只能通过HTTPS开头的域名访问

===================================================================================



使用愉快~