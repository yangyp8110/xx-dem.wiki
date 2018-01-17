# 安装centos 7
>选择GNOME安装，可以看到centos的桌面；否则安装的无桌面版。  
>安装时候选择网络和主机，打开网络配置

# 配置固定IP

> vi /etc/sysconfig/network-scripts/ifcfg-eno16777736 


```
BOOTPROTO="static"
ONBOOT="yes"
IPADDRO=192.168.159.129
PREFIXO=24
GATEWAYYO=192.168.159.2
DNS1=192.168.159.2
```

配置好，既可以使用Xshell登录了。