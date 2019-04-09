## 配置数据库主机

要实现数据库的审核和查询功能，需要在后台配置远程RDS数据库的账号信息

功能：
- SQL审核：用于SQL工单的审核、执行、数据字典。必须指定主库
- SQL查询: 提供查询功能，只读。一般指定从库，主要保证主库业务的安全，避免开发恶意查询阻塞业务


远程RDS数据库权限要求：
- 阿里云rds：读写权限
- 自建rds：CREATE/ALTER/DROP/INSERT/UPDATE/DELETE/SELECT/SUPER/REPLICATION SLAVE/REPLICATION CLIENT权限

## 配置
登陆后台：`http://opsql.example.com/admin`，用户名：admin，密码：1234.com

依次选择：`配置管理` --> `MySQL主机配置` ，分别添加远程RDS实例。

需要注意：
- 库表字符集：目前只支持utf8和utf8mb4
- 环境：选择当前rds锁属的环境
- 用途：如果作为审核，请选择「SQL审核」，作为查询，选择「SQL查询」
- 数据库的类型：如果是阿里rds，请务必选择「阿里云RDS」，否则请选择「非阿里云RDS」。若是选择错误，在执行gh-ost时，将会报网络无法连接的错误


## 维护定时任务
系统会自动维护2个定时任务
- 同步远程库元数据：对SQL审核功能有效，存储在表：auditsql_mysql_schems
- 同步远程库表结构元数据：对SQL查询功能有效

采集程序均不会采集如下库：'information_schema', 'mysql', 'percona', 'performance_schema', 'sys'

当前定时任务默认均为1分钟执行一次，在实际使用中，请务必调整为1小时执行一次。

登陆后台：`http://opsql.example.com/admin`，用户名：admin，密码：1234.com

依次选择：`定时任务` -> `PERIODIC TASKS`，自行进行更正


## FAQ
```text
1. 假如我只有一台数据库实例，且没有主从架构等，如何实现审核功能和查询
   可以对主机的IP做个CNAME，然后在后台以该主机进行绑定，选择不同的用途即可  
```