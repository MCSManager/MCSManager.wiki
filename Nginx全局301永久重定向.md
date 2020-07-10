通过配置网站的 **Nginx** 配置文件，可以做到基于 **http** 协议头或者基于端口号的301重定向(一般用于**https**跳转)  
以下是两种跳转的写法(仅限于Nginx)
```javascript
**http协议头形式**  
if ($scheme = http ) {return 301 https://$host:这里填要跳转到的端口$request_uri;}  
  
**端口形式**  
if ($server_port = 80 ) {return 301 https://$host$request_uri;}  
```
一般来说，内网用户想要让面板支持 **HTTPS** 的话，可以使用基于****协议头****形式的跳转