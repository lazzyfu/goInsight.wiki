目标数据库账号配置


**step5**：配置目标环境集群MySQL账号，实现审核和操作
```python
cd /data/web/AuditSQL/AuditSQL/
vim settings.py

# 远程mysql的用户名和密码
# 用来连接远程mysql库
# 所有mysql实例必须建立该用户和授权，用户名和密码自定义即可
# 下面的用户为：inception调用，inception使用的权限较大，因此我直接设置为了ALL PRIVILEGES
# create user 'incep_user'@'%' identified by 'Incep@123.com';
# grant all privileges on *.* to 'incep_user'@'%';
# flush privileges;
REMOTE_MYSQL_USER = 'incep_user'
REMOTE_MYSQL_PASSWORD = 'Incep@123.com'
```

```bash
vim settings.py

# 远程mysql的用户名和密码
# 用来连接远程mysql库
# 所有mysql实例必须建立该用户和授权，用户名和密码自定义即可
REMOTE_MYSQL_USER = 'incep_user'
REMOTE_MYSQL_PASSWORD = 'Incep@123.com'
```

假设您有三套环境，分别为：
测试环境、预发布环境、生产环境（生产环境，多集群，多实例）

1. 在所有环境的数据库中创建用户
```sql
create user 'incep_user'@'%' identified by 'Incep@123.com';
grant all privileges on *.* to 'incep_user'@'%';
flush privileges;
```

2. 访问:http://127.0.0.1/admin

打开：数据库主机配置

点击：增加数据库主机配置，完成填写

非生产环境，统一选择：主库，对应值为：1

生产环境：如果是数据执行审核目的，请选择：主库，对应值为：1，如果提供给用户查询，请选择：从库，对应值为：0


3. 配置采集任务（必须的，系统会自动采集配置实例的信息到表：auditsql_mysql_schema）

进入后台，PERIODIC TASKS -> Periodic tasks -> 增加PERIODIC TASKS 

输入：
```text
名称：收集schema信息
Interval: 新建个，every minute
```

最后观察表：auditsql_mysql_schema 是否有采集到信息