MySQL生产数据库查询授权
---------
**MySQL配置：**

MySQL非生产数据库不需要授权
MySQL生产环境数据库操作

前提：
为了保证生产环境主库的安全、因此开发的查询都会走从库，生产查询从库添加参数配置如下图：

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/slave-query.png)



```text
mysql非生产环境，所有登陆的用户均可读写

mysql生产环境，只有经过授权的登陆用户才能进行只读，考虑到生产环境性能，所有读都会在从库进行

mysql无需进行配置，仅需要授权即可

授权流程：
step1：登陆http://sqlaudit.example.com/admin，输入用户名：admin 密码：1234.com
step2：选择：账户配置 --> 账户，搜索需要授权的用户，点击该用户：FULLNAME，进入用户配置页面
ste3：找到：DATABASE授权库授权，然后选择数据库，保存即可完成授权
```

**MongoDB和Redis配置：**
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
