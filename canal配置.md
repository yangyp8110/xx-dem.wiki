## canal配置详解
> 一个标准的conf：
```
[root@yyp canal]# ll conf/
total 12
-rwxrwxrwx. 1 root root 2521 Apr  1 09:20 canal.properties ## 系统配置
drwxrwxrwx. 2 root root   47 Jul 15 07:23 example ## instance配置
-rwxrwxrwx. 1 root root 3055 Apr  1 09:20 logback.xml ## 日志文件
drwxrwxrwx. 2 root root 4096 Jul 14 22:51 spring ## spring instance模板
[root@yyp canal]# 

```
* [canal.properties](https://github.com/alibaba/canal/wiki/AdminGuide#properties%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)
* [instance.properties](https://github.com/alibaba/canal/wiki/AdminGuide#instanceproperties%E4%BB%8B%E7%BB%8D)
* [instance.xml配置文件](https://github.com/alibaba/canal/wiki/AdminGuide#instancexml%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)