**MongoDB和Redis配置：**

MongoDB和Redis的查询走的Xterm的形式，因此需要先配置Xterm

1.编辑settings.py文件
```python
# webshell主机，使用本机地址即可
WEBSHELL_HOST = '127.0.0.1'
WEBSHELL_PORT = 22
WEBSHELL_USER = 'webshell'
WEBSHELL_PASSWORD = 'webshell123.com'
```

```bash
创建webshell用户
ln -s /bin/bash /bin/rbash
useradd webshell -s /bin/rbash
echo 'webshell123.com' | passwd --stdin webshell
mkdir /home/webshell/bin
ln -s /usr/bin/mongo /home/webshell/bin/
ln -s /usr/bin/redis-cli /home/webshell/bin/
```

```text
mongodb和redis使用的是xterm.js和paramiko实现的终端，来实现查询，类似于xshell

# 创建mongodb和redis连接
step1：登陆http://sqlaudit.example.com/admin，输入用户名：admin 密码：1234.com
step2：选择：MSTATS --> MongoDB和Redis
step3：点击右上角：增加MONGODB和REDIS
输入：
# 如果是redis
用户命令：redis-cli -h 192.168.0.29 -p 6379
0: 线下环境，1: 生产环境: 1
命令描述：生产-redis-0.29_6379

# 如果是MongoDB
用户命令：mongo --host 192.168.0.52 -port 27017
0: 线下环境，1: 生产环境: 1
命令描述：生产-mongodb-0.52_27017

授权流程：
step1：登陆http://sqlaudit.example.com/admin，输入用户名：admin 密码：1234.com
step2：选择：账户配置 --> 账户，搜索需要授权的用户，点击该用户：FULLNAME，进入用户配置页面
ste3：找到：WEBSHELL授权，然后选择数据库，保存即可完成授权
```