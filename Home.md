# OpenWrt shadowsocks 翻墙 FAQ

### 如果想用chacha20 加密方式要怎么办呢
#### bf-cfb 速度又快又好用，不必用chacha20

### 按照本教程设置，并且修改了shadowsocks 服务端的配置文件shadowsocks.json里的server,server_port，password, method，路由器里要修改哪些地方
#### 修改这些地方：
* /usr/bin/shadowsocks-firewall: 1.0.9.8 to your real server IP
* /etc/shadowsocks.json: server,server_port, password, method
