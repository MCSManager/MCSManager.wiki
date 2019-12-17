这里将告知你如何配置面板与 apache 配置，来达到反向代理的目的。

**相关的 Issues**

https://github.com/Suwings/MCSManager/issues/146


**哪些需要代理**

面板需要一个 Websocket 链接，一个 http 链接。所以你需要将此两个协议均代理。


**Apache 基本配置（Ubuntu 14）**
```apache

# 需要的模块（可能路径会有些不同）
LoadModule proxy_module /usr/lib/apache2/modules/mod_proxy.so
LoadModule proxy_http_module /usr/lib/apache2/modules/mod_proxy_http.so
LoadModule proxy_wstunnel_module /usr/lib/apache2/modules/mod_proxy_wstunnel.so

# 代理面板的 Websocket 协议链接
ProxyPass "/websocket/ws" "ws://localhost:23333/websocket/ws"
# 代理面板的 http 协议链接
ProxyPass "/"  "http://localhost:23333/"
ProxyPassReverse "/"  "http://localhost:23333/"
```


**面板配置（面板版本 8.5.5）**

面板默认端口是 `23333`，无需修改。

进入 `public/common/URL.js` 文件，可以看见以下内容：
```javascript
// 如果要改成 https 请将这两个改成
// wss:// 和 https：//
MCSERVER.WS_PROTOCOL = 'ws://';
MCSERVER.HTTP_PROTOCOL = 'http://';

MCSERVER.URL = function (url, protocol) {
	var _protocol = protocol || MCSERVER.HTTP_PROTOCOL;
	var hostName = window.location.host; //要修改地方
	var openURL = hostName + '/' + url;
	return _protocol + openURL;
};
```

将 `var hostName = window.location.host;` 修改为:

```javascript
var hostName = 'xxx.xxxxxx.com' //这里的 localhost 修改为你的网站域名或 ip
//切记不要加 http://
```

**配置完成**


使用愉快~