# 配置数据库主机

要实现数据库的审核和查询功能，必须在此处配置目标实例数据库

```text
注意：
非生产环境，请统一选择：SQL审核（不要选择：数据查询，否则查询那里无法显示）
```

**前提**
```text
1. /etc/init.d/celeryd服务必须已经启动
2. 该系统到目标数据库网络必须是连通的
```

## 如下图

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/db_config_1.png)

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/db_config_2.png)

**提示**
```text
生产环境：需要定义2个实例，一个用途`审核`，一个用途`查询`。主要是考虑到生产业务安全，因此`查询`建议配置为：`审核`的从库
非生产环境：不需要定义2个实例，`审核`也支持`查询`
```

**配置**
1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`数据库管理` --> `数据库主机配置` --> `增加 数据库主机配置` ，根据自己的需求进行修改或增加

3. 在目标主机上创建账户(Inception需要，权限根据inception定义即可)
```sql
create user 'yops'@'%' identified by '123.com';
grant all privileges on *.* to 'yops'@'%';
flush privileges;
```
4. 配置采集任务，默认已配置（必须，系统会自动采集您刚才配置的实例的信息到表：sqlaudit_mysql_schemas）
```text
进入后台，PERIODIC TASKS -> Periodic tasks -> 增加PERIODIC TASKS 
输入：
名称：收集schema信息
Task(Register)：sqlquery.tasks.sync_schemas
Interval: 新建个every minute
```

**该系统不会采集如下的库：**
```text
'information_schema', 'mysql', 'percona', 'performance_schema', 'sys', 'test'
```

配置完成后，请确保celeryd服务运行，1分钟后，可以观察表：sqlaudit_mysql_schemas是否采集到信息

**若是没有采集到信息，请检查：**

1. sqlaudit服务器是否能否访问目标环境数据库

2. 是否存在不包含上述不采集的库名

3. 是否重复配置主机实例，若存在，删除sqlaudit_mysql_schemas库中的该主机