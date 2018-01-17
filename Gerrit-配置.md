## gerrit 默认配置
> 默认安装的gerrit配置
```
[gerrit001@localhost gerrit_site]$ cat etc/gerrit.config 
[gerrit]
	basePath = git
	canonicalWebUrl = http://localhost:8080/
[database]
	type = h2
	database = db/ReviewDB
[index]
	type = LUCENE
[auth]
	type = HTTP
[sendemail]
	smtpServer = localhost
[container]
	user = gerrit001
	javaHome = /usr/local/install/jdk1.8.0_111/jre
[sshd]
	listenAddress = *:29418
[httpd]
	listenUrl = http://*:8080/
[cache]
	directory = cache
```

## MySQL配置
   参考：[gerrit配置MySQL](https://github.com/yangyp8110/xx-dem/wiki/gerrit-%E9%85%8D%E7%BD%AE-MySQL)