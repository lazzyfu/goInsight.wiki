### 数据库账号配置
***

由于docker容器内已经部署了Inception服务，因此不需要单独在部署

**描述**
- 该账号被inception调用去处理数据审核和执行数据
- 目标数据库必须启用binlog

**假设有三个环境，分别为：测试环境、准生产环境、生产环境**

分别创建3个账号：

_下面的权限和账户信息均可根据自己的环境修改，但是权限必须依照inception的要求，具体参考inception官方文档对权限的需求_


- 测试环境：
```bash
create user 'test_user'@'10.%' identified by 'test@123.com';
grant all privileges on *.* to 'test_user'@'10.%';
flush privileges;
```

- 准生产环境：
```bash
create user 'pre_user'@'10.%' identified by 'pre@123.com';
grant all privileges on *.* to 'pre_user'@'10.%';
flush privileges;
```

- 生产环境：
```bash
create user 'pro_user'@'10.%' identified by 'pro@123.com';
grant all privileges on *.* to 'pro_user'@'10.%';
flush privileges;
```

如图：
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/db-list.png)

测试连接：
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/db-test.png)

使用：
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/db-show.png)