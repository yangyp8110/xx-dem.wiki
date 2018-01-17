## sbt简介
* [参考](http://www.importnew.com/4311.html)

## sbt 安装
* [下载地址](http://www.scala-sbt.org/download.html)下载 sbt-0.13.15.zip 版本
#### yum安装（不能安装参考下一步的手动安装）
```
[root@yyp play-2.2.6]# yum install sbt
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
 * base: ftp.sjtu.edu.cn
 * extras: ftp.sjtu.edu.cn
 * updates: mirrors.aliyun.com
No package sbt available.
Error: Nothing to do
[root@yyp play-2.2.6]# 
```
#### 手动安装
* [下载 sbt-0.13.15.zip](https://github.com/sbt/sbt/releases/download/v0.13.15/sbt-0.13.15.zip)


## 错误处理
#### 检查是否安装成功报错：
```
[root@yyp sbt]# start.sh sbt-version
Getting org.scala-sbt sbt 0.13.15  (this may take some time)...
You probably access the destination server through a proxy server that is not well configured.
```
* 参考[sbt配置 加速 问题解决 ](http://blog.csdn.net/wzq294328238/article/details/45169531)