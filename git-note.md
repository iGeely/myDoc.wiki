
__**# 换了电脑怎么办？**__* 
***


1. git clone 总是可用的，无需帐号；
2. git push 需要帐号密码。
     这是因为使用了 http 协议 instead of ssh.

如果不嫌烦，可每次 git push 的时候都输入帐号密码：
     [jack@localhost Hello-World]$ git push
Username for 'https://github.com': iGeely
Password for 'https://iGeely@github.com':
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/iGeely/Hello-World/'
[jack@localhost Hello-World]$ git push
Username for 'https://github.com': iGeely
Password for 'https://iGeely@github.com':
To https://github.com/iGeely/Hello-World

3.   查看使用的传输协议:
    $ git remote -v
origin  https://github.com/iGeely/Hello-World (fetch)                                    
origin  https://github.com/iGeely/Hello-World (push)


	* 重新设置成ssh的方式:

git remote rm origin
git remote add origin git@github.com:username/repository.git

[jack@localhost Hello-World]$ git remote -v
origin  git@github.com:iGeely/hello-world.git (fetch)
origin  git@github.com:iGeely/hello-world.git (push)

https://blog.csdn.net/toyijiu/article/details/73611874


4. 
1. git 可以用 https 方式访问也可以用 ssh 方式访问，其中 https 就是你每次要输入密码那种了，ssh的话可以不用输入密码，但是安全哪里来呢 —— 就是密钥！ 密钥git 密钥使用 ssh-keygen 生成，分为 私钥和公钥，私钥本地保存，公钥放到服务端，github,osc git 等都差不多的设置。
2. https 和 ssh 的仓库地址不一样，如 开源中国的仓库 上提供了个按钮让你复制，
htttps格式：https://git.oschina.net/user_name/project_name.git  (这个看着更好)
git 格式： git@git.oschina.net:user_name/project_name.git

$ git clone git://github.com/iGeely/hello-world.git
git push 免密码
https://bryceyang.github.io/blog/2017/05/25/Tips/#heading-git-push-%E5%85%8D%E5%AF%86%E7%A0%81

5. 修改为 ssh 后依然要用密码问题：
https://blog.csdn.net/superbfly/article/details/75287741
