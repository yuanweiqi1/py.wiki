第一步：安装与配置
1、在windows上安装git客户端，https://git-scm.com/download/win
2、一步步安装完成后，配置git账号、密钥
配置账户：
git config --global user.name "your.name"
git config --global user.name "your.email"
具体参见以下链接 ： https://jingyan.baidu.com/article/ab69b2708d09382ca7189f9b.html

第二步：在windows上新建远程库
打开Git Bash Here,
新建一个文件夹：mkdir py
添加一个文件：touch README.md
初始化文件夹：git init
添加文件：git add README.md
提交文件：git commit -m "first commit"
添加远程库：git remote add origin git@github.com/yuanweiqi1/py.git
push -u origin master


