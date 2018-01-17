## 配置Nginx反向代理
> gerrit配置：
```
[gerrit001@localhost gerrit_site]$ cat etc/gerrit.config 
[gerrit]
	basePath = git
	canonicalWebUrl = http://gerrit.yangyp.com
[database]
	type = mysql
	database = reviewdb
	hostname = localhost
	username = gerrit001
	port = 3306
[index]
	type = LUCENE
[auth]
	type = HTTP
[receive]
	enableSignedPush = false
[sendemail]
	smtpServer = smtp.163.com
	smtpServerPort = 25
	smtpUser = yangyp8110@126.com
[container]
	user = gerrit001
	javaHome = /usr/local/install/jdk1.8.0_111/jre
[sshd]
	listenAddress = *:29418
[httpd]
	listenUrl = proxy-http://127.0.0.1:8080/
[cache]
	directory = cache
[gerrit001@localhost gerrit_site]$ 
```

> 创建nginx登陆账号
```
  [root@localhost nginxServer]# htpasswd -c /home/gerrit001/gerrit.password admin
bash: htpasswd: command not found...
```
* 这个命令的详细解释：
  > * -c表示create，也就是新建的意思  
  > * 接下来跟上文件要创建的目录以及文件名，我们直接用绝对路径，表示将在 /home/gerrit001 目录下新建一个 gerrit.password 文件  
  > * 最后的admin表示要写入的用户名  
* 注意
  > 如果我们想新建别的用户，或者修改某个用户的密码，只需要把 -c 改成 -m 就好了，如果还是用 -c 并且路径不变的话，就会覆盖掉原来的文件。
  > `htpasswd -m /home/gerrit001/gerrit.password master` 

> 解决办法：安装httpd 
* 安装httpd
```
[root@localhost ~]# yum install httpd
# 设置开机启动
[root@localhost ~]# /sbin/chkconfig httpd on
Note: Forwarding request to 'systemctl enable httpd.service'.
ln -s '/usr/lib/systemd/system/httpd.service' '/etc/systemd/system/multi-user.target.wants/httpd.service'
# 启动httpd
[root@localhost ~]# /sbin/service httpd start
Redirecting to /bin/systemctl start  httpd.service
[root@localhost ~]# 
```
> 生成用户密码：
* 执行以下命令，按提示设置密码，文件保存到`/home/gerrit001/`目录下：
```
[root@localhost nginxServer]# htpasswd -c /home/gerrit001/gerrit.password admin
```
> nginx 准备
* 如果未安装nginx，先安装nginx（参考安装部分：[nginx安装](https://github.com/yangyp8110/xx-dem/wiki/Nginx%E9%85%8D%E7%BD%AE%E8%B4%9F%E8%BD%BD%E5%9D%87%E8%A1%A1-%E7%AC%AC%E4%B8%80%E7%AF%87)）
* 因为端口被httpd(Apache)占用了，所有将nginx端口改为 88
> 创建nginx自定义文件：`/etc/nginx/conf.d/`夹
```
[root@localhost nginxServer]# mkdir /etc/nginx/conf.d
[root@localhost nginxServer]# cd /etc/nginx/conf.d
[root@localhost conf.d]# vi gerrit.conf
```
> 创建nginx自定义文件：`/etc/nginx/conf.d/gerrit.conf`，greeit.conf文件内容：
```
server {
     listen *:88;
     server_name gerrit.yangyp.com;
     allow   all;
     deny    all;

     auth_basic "Welcomme to Gerrit Code Review Site!";
     auth_basic_user_file /home/gerrit001/gerrit.password;

     location / {
        proxy_pass  http://127.0.0.1:8080;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header Host $host;
     }
   }
```
* 命令解释
  > * 监听 88 端口，因为 80 端口被apache占用了，当然还可以设置成其他没有被占用的端口  
  > * `auth_basic` 是用于登录时弹出验证登录对话框提示信息  
  > * `auth_basic_user_file` 是我们输入用户名和密码之后要去验证是否匹配的文件，看到路径是放在我们的gerrit001用户目录下面
  > * location 部分指的的是当用户访问到 `http://gerrit.yangyp.com:88` 时，要指向的内容，这里面的proxy_pass 字段表示要做的反向代理，指向的是8080，就是我们之前新建好的gerrit的web监听端口，也就是说，当用户访问88端口时，nginx直接把这个请求代理到8080端口上去了

> 编辑nginx配置文件：在server节点上面加入包含 `/etc/nginx/conf.d/` 文件夹下的所有`.conf`文件
```
    # for more information.
    include /etc/nginx/conf.d/*.conf;

    server {
```
> 重启nginx：
```
[root@localhost nginxServer]# ./sbin/nginx -s reload
```
> 本机访问 (`192.168.74.131` 是虚拟机ip)
  * 配置host `gerrit.yangyp.com 192.168.74.131`
  * 本地浏览器输入 `http://gerrit.yangyp.com:88`，弹出身份认证框，输入配置的账号admin与密码即可登陆成功！

>显示页面如下：

![gerrit](https://github.com/yangyp8110/markdown-images/blob/master/git%2Bgerrit/nginx-gerrit.png)

## 卸载gerrit
* 如果你的安装过程出错了，或者觉得安装的不够好，比如文件位置什么的，你可以重新安装。
* 如果你的gerrit服务已经处于运行中，需要先执行下面的命令把它停掉 `[gerrit001@localhost gerrit_site]$ ./bin/gerrit.sh stop`
* 然后直接删除 `rm -rf gerrit_site/` 整个文件夹就好了

----
## 错误列表：
##### 配置账号与密码后，访问http://gerrit.yangyp.com:88 报 500 错误  
* 问题详细：
* 查看nginx错误日志：
```
[root@localhost nginxServer]# cat ./logs/error.log 
2017/04/03 05:50:24 [crit] 102770#0: *29 open() "/home/gerrit001/gerrit.password" failed (13: Permission denied), client: 192.168.74.1, server: gerrit.yangyp.com, request: "GET /favicon.ico HTTP/1.1", host: "gerrit.yangyp.com:88", referrer: "http://gerrit.yangyp.com:88/"
[root@localhost nginxServer]# 
```
* 出错情况：
  > * 如果你是在root用户下输入上面的命令 创建了 `gerrit.password` 文件到 `/home/gerrit001/` 目录中，你会发现在登录的时候永远登录不成功，永远会得到服务器500的错误页面。原因是 `/homt/gerrit001/` 文件夹的权限问题。  
  > * `/homt/gerrit001/` 是我们之前新建的gerrit001用户的，那么这个文件夹的权限是700，也就是只允许gerrit用户访问，其他组的用户是访问不了的，虽然这个文件的权限拥有root用户的所有权限，但是因为它放在700权限的文件夹下面，所以同样其他用户是访问不到的。通过nginx的日志可以清楚的看到访问拒绝的错误。
* 解决办法：
```
[gerrit001@localhost home]$ ll
total 8
drwx------.  9 gerrit001 gerrit001 4096 Apr  3 05:49 gerrit001
[gerrit001@localhost home]$ chmod 755 /home/gerrit001/
[gerrit001@localhost home]$ ll
total 8
drwxr-xr-x.  9 gerrit001 gerrit001 4096 Apr  3 05:49 gerrit001
[gerrit001@localhost home]$ 
```
##### 访问通过nginx反向代理访问`gerrit.yangyp.com:88`报错：
* 查看gerrit的错误日志：
```
[2017-04-03 05:52:25,172] WARN  org.eclipse.jetty.servlet.ServletHandler : /login/
java.lang.IllegalStateException: Missing project All-Projects
	at com.google.gerrit.server.project.ProjectCacheImpl.getAllProjects(ProjectCacheImpl.jav
a:110)
……
```
* 解决办法：
  * 重新安装gerrit：
     > drop database reviewdb  
     > rm -rf /home/gerrit001/gerrit_site  
     > 重新安装配置一遍  