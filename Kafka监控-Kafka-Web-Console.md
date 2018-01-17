## 参考
* [kafka的监控工具--kafka web console安装](http://blog.csdn.net/wuzhilon88/article/details/46300447)
* [Apache Kafka监控之Kafka Web Console](https://www.iteblog.com/archives/1084.html)

## 环境
> 本机运行监控依赖的条件
* jdk 1.8（[jdk1.8安装](https://github.com/yangyp8110/xx-dem/wiki/Centos-7-%E5%AE%89%E8%A3%85Java-8)）
* play-2.2.6.zip(Play Framework 2.2.6)（[下载地址](https://www.playframework.com/download)）
* zookeeper-3.4.10.tar.gz（[Zookeeper](https://github.com/yangyp8110/xx-dem/wiki/zookeeper%E5%8D%95%E6%9C%BA%E4%BC%AA%E9%9B%86%E7%BE%A4)）
* kafka_2.11-0.11.0.0.tgz（[Apache Kafka](https://github.com/yangyp8110/xx-dem/wiki/kafka%E5%AE%89%E8%A3%85)）
## 安装play
```shell
[root@yyp softpackages]# unzip play-2.2.6.zip 
[root@yyp softpackages]# mv play-2.2.6 /usr/local/install/
[root@yyp softpackages]# cd /usr/local/install/
[root@yyp install]# ll
total 12812
drwxr-xr-x. 6 root  root       92 Apr 16 06:10 apache-maven-3.5.0
drwxr-xr-x. 6 root  root       48 Jul 14 22:51 canal
drwxr-xr-x. 8    10  143     4096 Sep 22  2016 jdk1.8.0_111
drwxr-xr-x. 3 root  root       32 Jul 16 03:24 kafka
drwxr-xr-x. 4 nexus 1006       48 Apr 16 06:55 nexus
drwxr-xr-x. 3 root  root       49 Feb 19 06:37 nodejs
drwxrwxr-x. 5 root  root     4096 Nov 13  2014 play-2.2.6
drwxr-xr-x. 5 root  root     4096 Jul 15 12:15 zookeeper
[root@yyp install]# 

## 配置环境变量
[root@yyp install]# vi /etc/profile
  # play framework
  export PATH=$PATH:/usr/local/install/play-2.2.6
  # play framwork
[root@yyp play-2.2.6]# source /etc/profile
## 检查是否安装成功
[root@yyp play-2.2.6]# play
play:      SoX v14.4.1

play FAIL sox: Not enough input filenames specified
……
```
## 安装kafka console
* 从[kafka-web-console](https://github.com/claudemamo/kafka-web-console)下载源码
* [安装sbt](https://github.com/yangyp8110/xx-dem/wiki/sbt-%E5%AE%89%E8%A3%85)
```
[root@yyp softpackages]# unzip sbt-0.13.15.zip
[root@yyp softpackages]# mv sbt /usr/local/install/sbt-0.13.15/
```

