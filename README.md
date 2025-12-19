# git-test
## 前端学习第一天 2025-12-19
### 学习内容
#### 1. 学习安装vscode
#### 2. 安装vscode所需要的3个插件
Prettier、Path Intellisense、ESLint
#### 3. 学习在github上创建一个仓库
1、首先安装git
2、进入git 命令行
3、在github上新建一个仓库命名为 git-test
4、在自己电脑上创建一个文件夹也命名为 git-test
5、git命令行进入到 git-test目录
6、使用以下命令将本地文件夹连接到github上的远程储存库
    echo "# git-test" >> README.md #新建一个README文件
    git init #初始化git仓库
    git add README.md #将README.md文件添加到本地仓库
    git commit -m "first commit" #提交文件并附上提交信息
    git branch -M main #将当前分支命名为main，就是这个项目的主分支
    git remote add origin https://github.com/<username>/git-test.git #添加原创仓库地址
    git push -u origin main #将已提交到本地仓库的代码推送到远程仓库
