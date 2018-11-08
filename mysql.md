## 配置数据库主机

要实现数据库的审核和查询功能，必须在此处配置目标实例数据库

**前提**
```text
1. celeryd服务必须已经启动
2. 该系统到目标数据库网络必须是连通的
```

## 如下图

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/db_config_1.png)

**提示**
```text
用途：
- SQL审核：提供SQL的审核、执行
- 查询_只读：提供查询授权，权限为只读(SELECT)
- 查询_读写：提供查询授权，权限为读写(UPDATE/INSERT/DELETE/SELECT)
```

**配置**
1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`数据库管理` --> `数据库主机配置` --> `增加 数据库主机配置` ，根据自己的需求进行修改或增加

3. 在目标主机上创建账户
```sql
# 必须要有CREATE/ALTER/DROP/TRUNCATE/INSERT/UPDATE/DELETE/SELECT/SUPER/REPLICATION SLAVE/REPLICATION CLIENT权限
# 阿里云的RDS只需要对账号授权为：读写权限即可
create user 'sqlaudit'@'%' identified by '123.com';
grant all privileges on *.* to 'sqlaudit'@'%';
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

## FAQ
```text
1. 假如我只有一台数据库实例，且没有主从架构等，如何实现审核功能和查询
   可以对主机的IP做个CNAME，然后在后台以该主机进行绑定，选择不同的用途即可  
```