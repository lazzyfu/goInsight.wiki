MySQL生产数据库查询授权
---------
**MySQL配置：**

MySQL非生产数据库不需要授权，因此只需要对生产生产环境数据库进行读授权即可

为了保证生产环境主库的安全、因此开发的查询都会走从库，生产查询从库添加参数配置如下图：

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/slave-query.png)


授权流程：

step1：登陆http://sqlaudit.example.com/admin，输入用户名：admin 密码：1234.com

step2：选择：账户配置 --> 账户，搜索需要授权的用户，点击该用户：FULLNAME，进入用户配置页面

ste3：找到：DATABASE授权库授权，然后选择数据库，保存即可完成授权


