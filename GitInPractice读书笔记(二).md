## T15: 使用 `git mv` 给文件改名或移动文件位置
文件系统中文件直接改名相当于删除原有文件,并创建新文件. 这样文件的历史记录就不会保存下来.
因此建议通过 `git mv` 来进行改名或移动文件
```
git mv <filename> <new-filename> #文件改名或移动位置
git mv [-f|--force] <filename> <new-filename>  # 强制
```

git mv 后文件直接放入stage area,可通过 git commit 直接进行提交

## T16: 使用 `git rm` 删除文件
```
git rm <filename>  #删除文件
git rm -r <directory> #递归删除某个目录
git rm -f <filename> #对于未提交的文件强制删除

```

git rm后可通过 git commit 直接进行提交

## T17:  使用 `git reset`还原文件到上次提交状态
```
git reset --hard #将stage area和工作区的内容均还原
git reset --mixed #--mixed可以不写. 这是默认设置, 将数据从stage area还原到工作区. 
git reset --soft #stage area和工作区内容均不发生变化, 但HEAD指向上次的commit
```

注意:
**git commit --amend == git reset --soft HEAD^ + git commit --reedit-message**

## T18: 使用 `git clean` 删除工作区的文件
```
git ls-files  #查看归档文件(包括stage area和commit的文件)
git ls-files --others  #查看非归档文件
git clean [--force|-f] # 删除工作区的文件. 注意: 不是目录
git clean -d [--force|-f] #删除工作区的目录
```

## T19: 使用 .gitigonre 来忽略文件

## T20: 删除被忽略的文件
```
git clean --force -X  # git clean命令已经介绍过了, 删除工作区文件. -X用来指明删除被.gitignore配置忽略的文件
```

## T21: 使用 `git stash` 来保存变化
使用 `git stash` 需要注意:
- 对于已经归档文件的变化, 不需要先通过 `git add` 添加到stage area; 但对于未归档的文件, 需要先通过 `git add` 将文件放入stage area
- `git stash` 类似于堆栈操作. 每次stash都放在栈的最上面, 默认也从最上面开始拿

```
git stash save   # 堆栈存储. save可省略
git stash list   #查看存储堆栈信息
```

## T22: 使用 `git stash pop` 还原变化
```
git stash pop  #还原并删除最上面的堆栈记录
git stash list  #查看存储堆栈信息. 如果堆栈只有一条数据, 则此时显示结果为空 
```

## T23: 使用 `git stash clear` 清空堆栈信息
```
git stash clear #stash堆栈清空. 注意,并不会像 git stash pop 一样进行数据还原
```

## T24: 使用 `git update-index --assume-unchanged` 让git认为某个文件未发生变化
有时候, 我们在对一个文件做修改时, 希望git不要认为此文件发生了变化. 
```
git update-index --assume-unchanged <filename1> <filename2> ... #让git认为文件未发生变化
```
git update-index --assume-unchanged命令只能使用在文件上, 而不是目录上. 

## T25: 使用 `git ls-files -v` 显示所有假定未变化的文件
```
git ls-files -v  

#输出结果
H .gitignore
h 01-IntroducingGitInPractice.asciidoc   # h表示此文件未assume-unchanged文件
```

## T26: 使用 `git update-index --no-assume-unchanged` 取消assume-unchanged
```
git update-index --no-assume-unchanged <filename1> <filename2> ...
```

## T27: 只显示特性的历史记录
```
git log --author <author-name> [--after <date>|--since <date>] --grep 'regex'

git show   # 只显示一条提交记录 
```

## T28: 使用 `git merge --no-ff` 来生成合并提交(merge commit)
默认情况下,如果
- 当前分支没有提交, 而来源分支有提交的情况下, 使用 fast forward 方式来进行合并. 来源分支的commit作为当前分支的下一个commit, 不产生merge commit
- 当前分支和来源分支都有提交, 但没有冲突的情况下, 使用 no fast forward 方式来进行合并.会有 merge commit
- 当前分支和来源分支都有提交, 但存在冲突的情况下, 需要先解决冲突

在上述一情况下, 如果不想使用 fast forward 方式合并, 可明确指出
```
git merge --no-ff <branch-name>   #明确从另一个分支合并时, 不使用fast forward这种方式. 
```

merge策略: 这个略了. 只需要记住但分支merge默认使用recursive策略, 多分支merge默认使用octopus


## T29: 解决merge冲突
当merge时如果产生冲突, 会显示类似如下内容:
```
<<<<<<< HEAD
test git merge 3

test git merge 4
=======
test git merge 5
>>>>>>> new-branch

```
其中, <<<<<<< HEAD表示当前分支, =====表示分隔符, >>>>>>> new-branch表示来源分支内容
我们需要手动解决冲突后, 执行git add 和 git commit 来完成分支合并

## T30: 使用 `git tag` 来创建标签
tag用来给一个分支打上标签. 
```
git tag <tag-name>  #打标签
git tag			#显示分支上的所有标签
git tag --force  <tag-name>  #更新标签
git tag --delete <tag-name>	 #删除标签
``` 

注意: git push并不会将tag推送到远程, 需使用 git push -tag 命令

## T31: 使用 `git cherry-pick` 选择一个分支中的一个或几个commit进行合并
有时候, 我们并不想合并完整的分支, 只想合并分支中的一个或几个commit,这就可以采用 git cherry-pick 来实现.
```
git cherry-pick <commit-id>
```

## T32: 使用 `git revert` 还原以前的commit

## T33: 使用 `git reflog` 查看所有历史记录
git reflog = git log --walk-reflogs --abbrev-commit --pretty=oneline
```
git reflog

#输出
e373b61 HEAD@{0}: commit: git revert
473a065 HEAD@{1}: commit: test git revert2
3137d76 HEAD@{23}: commit: origin
50ba0ab HEAD@{24}: reset: moving to HEAD^
bfb1c99 HEAD@{25}: checkout: moving from chapter-spacing to master
......
```

## T34: 使用 `git reset` 还原以前的commit
上面我们说了可以用 git revert 来还原以前的commit, 这个同样可以通过git reset来实现
```
git reset --hard HEAD^ #还原到上一个commit
git reset <commit-ref>  #还原到某个commit ref
```
git reset和git revert区别在于:
- git revert 是生成一个新的提交来撤销某次提交，此次提交之前的commit都会被保留
- git reset 是回到某次提交，提交及之前的commit都会被保留，但是此次之后的修改都会被退回到暂存区

## T35: 使用 `git rebase` 来变基某个分支
对于两个分支: origin和mywork. 当采用merge方式时:
![git merge](attachment/img/2/git-merge.png)

当采用rebase方式时:
![git rebase](attachment/img/2/git-rebase.png)

## T36: 使用 `git config  --global` 进行全局配置
```
git config --global <key> <value>  #全局属性配置
git config --global --unset <key>  #删除全局属性配置
```
全局配置在文件 ~/.gitconfig 中

## T37: 使用 `git config` 进行仓储配置
```
git config [--local] <key> <value>  #仓储属性配置. --local可不写
gti config [--local] <key>  #仓储属性查看
```
仓储配置在文件 $REPO_HOME/.git/config 中

## T38: git config 配置项
- color.ui: 配置为auto, 会以颜色显示在终端上  (1.8.4版本后有效)
- push.default:默认push策略. 2.0版本后默认为simple策略, 运行 git push只会推送当前分支. 2.0版本前默认为match策略, 即 git push 时所有和远程分支匹配的本地分支都会被推送. 
- fetch.prune: 是否自动清理本地的远程分支引用. 当远程分支被删除后, 本地的远程分支引用只有在调用 git remote prune 命令后才会被清除. 如果希望每次从远程分支fetch或push时自动清除被删除的远程分支引用, 可将此值设置为1
- core.excludesfile: 设置全局gitignore文件. 
- help.format:help展现新式. 当设置为web时会在网页中打开
- help.autocorrect: 设置为1会进行自动拼写错误纠正

## T39: 命令别名
```
git config --global alias.ultimate-log "log --graph --oneline --decorate" # 给 log --graph --oneline --decorate创建了一个别名 ultimate-log
```
这样可通过  git ultimate-log 来替代  git log --graph --oneline --decorate