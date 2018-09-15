# 配置数据库主机

要实现数据库的审核和查询功能，必须在此处配置目标实例数据库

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



目标数据库账号配置
---------
前提：/etc/init.d/celeryd服务必须已经启动

假设您有三套环境，分别为：测试环境、预发布环境、生产环境(支持多实例或多集群)

如果您需要对这些环境进行审核或提供查询功能，那么您需要对每套环境进行绑定

配置模板如下图：
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/db_config.png)

**step1**：指定用户名和密码

```bash
vim /data/web/AuditSQL/AuditSQL/settings.py

# 配置连接远程各个环境mysql的用户名和密码
# 所有mysql实例必须建立该用户和授权，用户名和密码自定义即可
REMOTE_MYSQL_USER = 'incep_user'
REMOTE_MYSQL_PASSWORD = 'Incep@123.com'
```

**step2**：在所有环境的数据库中创建用户，这个权限是Inception需要的
```sql
create user 'incep_user'@'%' identified by 'Incep@123.com';
grant all privileges on *.* to 'incep_user'@'%';
flush privileges;
```

**step3**：访问:http://sqlaudit.example.com/admin
```text
打开：数据库主机配置
点击：增加数据库主机配置，完成填写

非生产环境：
统一选择：主库，对应值为：1

生产环境：
如果是数据执行审核目的，请选择：主库，对应值为：1
如果提供给用户查询，请选择：从库，对应值为：0
```

**step3**：配置采集任务（必须的，系统会自动采集您刚才配置的实例的信息到表：auditsql_mysql_schema）
```text
进入后台，PERIODIC TASKS -> Periodic tasks -> 增加PERIODIC TASKS 
输入：
名称：收集schema信息
Task(Register)：mstats.tasks.sync_schemas
Interval: 新建个every minute
```

**注意：**
```
该系统不会采集如下的库：
'information_schema', 'mysql', 'percona', 'performance_schema', 'sys', 'test'
```

配置完成后，请确保celeryd服务运行，1分钟后，可以观察表：auditsql_mysql_schema是否采集到信息

若是没有采集到信息，请检查：
1. sqlaudit服务器是否能否访问目标环境数据库
2. 是否存在不包含上述不采集的库名