msysGit 下载地址：http://msysgit.github.io/   
安装的过程注意一下安装选项

TortoisGit 下载地址：http://download.tortoisegit.org/   
32位和64位需要分开下载安装；   
安装的时候务必把360安全卫士关了！！   

只安装TortoisGit是不行的，必须先有Git客户端程序才行   

为了避免push的时候重复输入密码需要安装git-credential-winstore   
下载地址：http://gitcredentialstore.codeplex.com/

安装完Git后必须进行一点简单的设置，否则Git不允许提交代码。

在随便一个文件夹上右键，找到Git Bash Here，然后在命令行里输入以下内容，每一行回车一次：

	git config --global user.name "Your name"
	git config --global user.email "Your email address"

现在可以干活了，但是为了干得更爽，最好再多点配置：

	git config --global push.default simple
	git config --global color.ui true
	git config --global alias.co checkout
	git config --global alias.cm commit
	git config --global alias.st status
	git config --global alias.br branch

Git常用命令：

	git pull
	git push
	git add *.cpp	; 添加新文件或修改后的文件至暂存区
	git commit -m "Messages"	; 先 add 后 commit
	git commit -a -m "Messages" ; 无需 add 直接 commit
	git clone "Git Url"		; clone
	git checkout "Branch name"	; 切换分支
	
