* 环境变量文件路径： `/etc/profile`
  * 配置后立即生效： `source /etc/profile`
* Host路径：`/etc/hosts`
* 防火墙(firewall)：`/etc/sysconfig/iptables`
* 查看正在进行的java进程：`ps -ef | grep java`
* 查看端口是否被占用：(有占用会输出端口使用PID等信息)
  * `lsof -i:8083`
  * `netstat -anp | grep 8080`
* 统计某个文件里关键词出现的次数：`grep 'keyword' file.log | wc -l`
  * grep 'java' logs/start.log | wc -l
* 查看磁盘空间
  * 查看整个磁盘还剩多少空间：`df -h`
  * 当前文件夹下磁盘使用情况：`du --max-depth=1 -h`
    * `du --max-depth=1 -h` 命令来查找磁盘的使用情况，默认是当前的路径。
    * 其中 `-h` 参数是为了方便你读懂每个文件的大小，如果没有这个参数显示的文件大小就没有k,M,G等。
    * 得到结果中，前面n-1行的是该目录下每个文件夹的大小。最后一行显示的是该目录总的大小。
  * 当前目录总的大小：`du -sh` (和 `du --max-depth=1 -h` 最后一行一样)
    * 也可以使用命令`du -h --max-depth=0`
    * 指定路径查看：`du -sh /root/sw`
* scp命令
  * 将本机 /etc/profile 文件同步到 slave1(ip) 的/etc路径下
    > `scp /etc/profile root@slave1:/etc/`
  * 指定端口同步文件夹
    > `scp -P 1003 -r kafka_2.11-0.11.0.0/ root@192.168.74.131:/usr/local/install/`

指定端口递归同文件夹示例：
```shell
[root@yyp kafka]# scp -P 1003 -r kafka_2.11-0.11.0.0/ root@192.168.74.131:/usr/local/install/
The authenticity of host '[192.168.74.131]:1003 ([192.168.74.131]:1003)' can't be established.
ECDSA key fingerprint is b8:cd:43:2b:f9:bc:01:a0:00:bd:83:39:ac:86:cb:c1.
Are you sure you want to continue connecting (yes/no)? y
Please type 'yes' or 'no': yes
Warning: Permanently added '[192.168.74.131]:1003' (ECDSA) to the list of known hosts.
root@192.168.74.131's password: 
```