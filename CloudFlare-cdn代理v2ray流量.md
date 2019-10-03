### 准备工作
准备域名和vps, 注册好cloudflare

### 更改cloudflare nameserver
登录cloudflare，添加site, 填上准备好的域名, 然后去域名注册商里将domain的nameserver改为Cloudflare的nameserver, 让域名解析由cloudflare来接管。真正切换可能需要点时间(不超过24h)

### 添加vps ip
切换为Cloudflare的nameserver后，去Cloudflare的dns设置里添加vps ip, 注意目前Proxy status为DNS only状态(主要是让开启tls申请证书时让域名真正解析到vps ip 而不是cloudflare代理的ip, 才能成功申请到证书。仅用80端口ws可以不用管这个)

### 安装v2ray
登录vps，运行脚本安装v2ray:  
```
source <(curl -sL https://git.io/fNgqx) --zh
```
运行完后,输入 `v2ray cdn`, 选择80端口(也可以选443端口,亦即开启tls+ws,会有证书生成,80端口就不用证书), 输入走cdn的域名,更改完生成vmess字符串。

可以运行`v2ray add`建多个端口, 然后`v2ray cdn`再切换为cdn 来同时代理80端口和443端口的CloudFlare cdn流量

### 开启cloudflare流量代理
去cloudflare dns设置里将云朵点亮, 变为Proxied状态, 开启cloudflare流量代理。如果是443端口，SSL状态务必设置为**FULL**