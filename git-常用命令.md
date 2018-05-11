### 一、创建和销毁：
* 查看分支：
  * 查看当前分支 git branch
  * 查看所有分支 git branch -a
    ```
    $ git branch -a
      bugfix
      master
    * origin
      remotes/origin/HEAD -> origin/master
      remotes/origin/master
      remotes/origin/origin
    ```
* 创建分支：
  * 创建本地分支 git branch `<name>`
  * 创建远程分支 git push origin `<name>`
  * 建立本地和远程分支联系 git branch --set-upstream-to origin/release/release_20180517 release/release_20180517
      Branch release/release_20180517 set up to track remote branch release/release_20180517 from origin.

* 切换分支：git checkout `<name>`
* 创建+切换分支：git checkout -b `<name>`
   > 相当于以下两条命令：
   >> git branch `<name>`
   >>
   >> git checkout `<name>`
* 合并某分支到当前分支：git merge `<name>`
* 删除分支：
  * 删除本地分支 git branch -d `<name>`
  * 删除远程分支 git push origin :`<name>`（origin 与 : 之间有空格）
> 示例

```shell
//从当前分支创建远程分支origin
$ git push origin origin

//查看所有分支（本地 和 远程）
$ git branch -a
  bugfix
  master
* origin
  remotes/origin/HEAD -> origin/master
  remotes/origin/master
  remotes/origin/origin

//删除本地分支
$ git branch -d bugfix
Deleted branch bugfix (was b010e02).
$ git branch -d origin
Deleted branch origin (was e605a18).

//删除远程分支($ git push origin :远程分支名)
$ git push origin :origin
remote: Processing changes: refs: 1, done
To ssh://192.168.23.37:2928/XX/project.demo
 - [deleted]         origin

//查看所有分支，本地分支`bugfix`,`origin`和远程分支`origin`已经删除
$ git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/master
```
### 二、合并和冲突
* 合并前要先切回`要并入`的分支。以下表示`Dev_20170406`分支合并入`master`分支:
> git checkout master  
> git merge Dev_20170406  
* 冲突的时候，git会报出哪些文件冲突，这时候需要手动解决完冲突方可提交。
* 通过git status查看冲突文件。
> git status
```
index.html: needs merge
# On branch master
# Changed but not updated:
# (use "git add <file>..." to update what will be committed)
# (use "git checkout -- <file>..." to discard changes in working directory)
#
# unmerged: index.html
#
```
解决完冲突，这时候需要手动标识该冲突已经解决，类似svn的resolved。
> git add index.html  
> git status  
* 未显示冲突信息，这时候就可以提交了。
> git commit -m "Dev_20170406"

### 三、管理多个分支
* 前面提到，git非常推荐频繁使用分支，在大量分支的情况下，我们需要对分支做好管理，通过-v可以看到最后一次提交日志。
> git branch -v

* 通过--merged和--no-merged来查看分支是否已经合并完成。
> git branch --merged

* 未合并的分支，在删除时会提示分支未合并。
> git branch -d product

* 将master分支(本地分支)push到服务器上去
> git push origin master

推荐一篇很好的git教程：[git图文教程](http://www.cnblogs.com/hf8051/p/5200576.html)