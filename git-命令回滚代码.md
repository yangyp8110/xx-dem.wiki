**此方法回滚后会丢失掉更改**
## 通过sha1来回滚
#### 查看所有分支
$ git branch -a
```
* Br_Dev_xxxx_2017-6-21
  Br_Dev_xxxx_2017-6-22
  Br_Dev_xxxx_2017-5-24
  Br_Test_Main
  master
  remotes/origin/Br_Dev_xxxx_2017-6-21
  remotes/origin/Br_Dev_xxxx_2017-6-22
  remotes/origin/Br_Dev_xxxx_2017-5-24
  remotes/origin/Br_Test_Main
  remotes/origin/HEAD -> origin/master
```
查看当前分支。如果不在当前分支，切换到当前分支（git checkout Br_Dev_xxxx_2017-6-21）。

#### 查看提交记录
* `$ git log --pretty=oneline` 命令查看sha1记录
```shell
$ git log --pretty=oneline

e605a1800b3a2c7df52d348449121ec3d3d295d7 # 邮箱                                                                                                                                                                                                                    
b010e02ec4a4690f265afc062f8d92154c896e46 # 邮箱                                                                                                                                                                                                                    
5b05c998d0d8d4e66b254e12ab4d38b2ff17f14a # log详细       

```
* $ git log -2 (查看最近2次提交记录)
```git
commit dbdfb4d4d427a0fdfa5cd4945a8aa2b6b9b12d96
Author: XXX <xxx@xxx>
Date:   Thu Jun 29 13:01:34 2017 +0800

    # test reset

commit 6460a4ab7f507f3217c73a57dcdf08e8dacd04e5
Author: YYY <yyy@yyy>
Date:   Wed Jun 21 11:33:58 2017 +0800

    commit comments

    Change-Id: I1982c83d11a60048f9023f6a12cf962405901361
```

#### 回滚
##### 回滚到需要的版本（撤销 `commit dbdfb4d4d427a0fdfa5cd4945a8aa2b6b9b12d96` 回滚到上一版本）
> $ git reset --hard **6460a4ab7f507f3217c73a57dcdf08e8dacd04e5**

##### 强制提交到远程仓库
> $ git push -f origin **Br_Dev_xxxx_2017-6-21**


#### 再次git pull 
发现已经回滚，并且无 `# test reset` 版本的记录

## 通过tag回滚
#### 提交完代码，打上tag标记
> `$ git tag -a v1.0 -m 'version 1.0'`
#### 查看tag
> `$ git tag` 或 `$ git show v1.0`
#### 推送tag到远程分支
> `$ git push origin v1.0`
#### 签出tag
* 签出分支并签出tag(第一次签出分支同时签出tag)
  > `$ git checkout -b branchName v1.1`
* 签出已存在的分支
  > `$ git checkout v1.1`
#### 回滚
* 利用tag将master回滚到v1.0版本
```shell
//查看所有分支
$ git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/master

//查看master的所有的tag（v1.1是新版）
$ git tag
v1.0
v1.1

//从master签出 v1.0
$ git checkout v1.0
Note: checking out 'v1.0'.

//从v1.0签出bugfix分支,此时bugfix已经是要回滚的版本了
$ git checkout -b bugfix
Switched to a new branch 'bugfix'

//强制提交bugfix分支到远程master分支
$ git push origin bugfix:master -f
Total 0 (delta 0), reused 0 (delta 0)
remote: Processing changes: refs: 1, done
To ssh://192.168.23.39:24518/xx/project-demo
 + e605a18...b010e02 bugfix -> master (forced update)
```

>这时候远程仓库代码已经恢复至tagv1.0的状态。  
>但是还有个问题，我们的master分支依旧处于tag v1.1的状态。  
>这时候我们可以粗暴的将commit的版本进行回退，使用命令 git reset --hard commit-id

```shell
//切换到本地master分支
$ git checkout master
Your branch is behind 'origin/master' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)
Switched to branch 'master'

//获取v1.0的sha1值
$ git show v1.0
……
'version 1.0'

commit e605a1800b3a2c7df52d348449121ec3d3d295d7

//将本地master回退v1.0
$ git reset --hard e605a1800b3a2c7df52d348449121ec3d3d295d7
```
> 这样就回退到v1.0的commit的状态了。

* 完成回滚后，删除bugfix分支：
```shell
$ git branch -d bugfix
Deleted branch bugfix (was e605a18).
```