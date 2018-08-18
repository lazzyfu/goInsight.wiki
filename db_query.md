数据库查询授权和配置
---------
MySQL配置：
```text
mysql非生产环境，所有登陆的用户均可读写

mysql生产环境，只有经过授权的登陆用户才能进行只读，考虑到生产环境性能，所有读都会在从库进行

mysql无需进行配置，仅需要授权即可

授权流程：
step1：登陆http://sqlaudit.example.com/admin，输入用户名：admin 密码：1234.com
step2：选择：账户配置 --> 账户，搜索需要授权的用户，点击该用户：FULLNAME，进入用户配置页面
ste3：找到：DATABASE授权库授权，然后选择数据库，保存即可完成授权
```

