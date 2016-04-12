## 其他技巧
### 命令使用查看
```
git <command-name> --help
```

### Ref
每次提交都有个指针相对应, 此称之为Ref.

分支名称用于表示这个分支上最新的提交. 比如:

master对应master分支上最新的提交

master~1(也可以用master^)表示分支最新提交的上次提交

master~2(也可以用master^^)表示分支最新提交的上上次提交

HEAD代表当前分支的最新提交. 因此如果当前分支为master, 则master和HEAD指引的是相同的提交.

### 避免数据丢失
git中有很多命令会导致数据的丢失. 比如 git reset --hard 或 git checkout --force 都会对当前未commit的数据丢失. 为避免这一问题, 我们应该采用 **commit early and commit often** 的策略


## T1: 使用 `git init` 创建仓储

```
git init <repository-name>  #创建一个repository-name为名称的仓储

git init  # 在当前目录创建仓储

```

## T2: 使用 `git add`, `git commit` 创建提交
![git add/commit/checkout流程](attachment/img/1/git-add-commit-checkout.png)

```
git add <fileName>   #将文件加入stage area
git add              #将当前目录及子目录加入stage area
```

git add之后在 .git目录下会存在一个index文件

git commit详细表示:
![git commit详情](attachment/img/1/git-commit-detail.png)

```
git commit [--message|-m] ""  #提交
```

## T3: 使用 `git log`, `gitk`, `gitx`查看历史
```
git log
gitk  #windows下图形方式显示历史
gktx  #linux下图形方式显示历史
```

## T4: 使用 `git diff` 来显示两次提交的差异
```
git diff master~1 master #显示上次提交和当前的区别
git diff master~1 master -- <filename> #显示某个文件上次提交和本次的区别
git diff #显示当前工作空间(非stage area)和当前提交的区别
git diff master #显示工作空间或stage area和master分支当前提交的区别
git diff --stat
git diff --word-diff
```

## T5: 使用 `git remote add` 添加远程仓储
```
git remote add origin <remote-repo>  #添加远程仓储,名称为origin
git remote --verbose  #查看远程仓储信息
git remote remove origin #删除origin远程仓储
```

## T6: 使用 `git push` 推送到远程仓储
```
git push [--set-stream|-u] origin master #推送到远程. 设置 -u或--set-stream 后后续推送不再需要执行 git push origin master, 只需简单的 git push
git push --all #将所有分支和tag推送到远程
git push --force #不进行远程分支检查, 强制推送. dangerous!!
```
## T7: 使用 `git clone` 复制远程仓储到本地
```
git clone https://github.com/18965050/GitInPractice.git #clone远程仓储到本地
git cone --depth <number> #浅拷贝,使用受限. 不能clone/push/fetch
```

git clone远程仓储会自动设置origin为远程仓储的引用

## T8: 使用 `git pull` 来拉取远程仓储的变化
```
git pull #采用fast-forword方式
git pull --rebase #采用rebase方式
```

## T9: 使用 `git fetch` 将远程变更更新到本地, 但不修改本地分支
git pull=git fetch + git merge
```
git fetch
git pull #在执行git fetch之后, git pull=git merge origin/master
```

## T10: 使用 `git branch` 在当前分支创建新的本地分支
```
git branch <branch-name> #在当前分支创建一个新分支. 如果当前分支为master,此命令等价于 git branch <branch-name> master
git branch   #显示本地分支
git branch <branch-name> <exist-branch-name> #从一个已知的分支创建新分支
```

## T11: 使用 `git checkout` 检出本地分支
```
git checkout <branch-name> #检出摸个本地分支
git checkout --force <branch-name> #默认情况下, 如果当前分支有代码未提交, git checkout会失败; 这种情况可使用 --force 参数

git push --set-stream origin chapter-two  #再将新的本地分支推送到remote
```

## T12: 使用 `git merge` 将一个分支合并到当前分支
```
git merge <branch-name>  #从<branch-name>分支合并到当前分支
```

merge有时候会产生merge conflict. 

## T13: 使用 `git push --delete` 删除远程分支
```
git push --delete origin <branch-name> #删除远程分支
```

## T14: 使用 `git branch --delete` 删除本地分支
```
git branch --delete <branch-name> #删除本地分支
```
**注意: 先删除远程分支, 再删除本地分支.这是由于在删除本地分支时git会检查本地分支的变化是否都推送到远程分支上去了.因此先删除远程, 再删除本地分支,git就不会检查了.**

