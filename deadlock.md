死锁监控配置
***

进入后台，PERIODIC TASKS -> Periodic tasks -> 增加PERIODIC TASKS 

```text
名称：监控死锁
Task(registered)：mstats.tasks.detect_deadlock
Interval: every 2 minutes
Arguments: ["zongxxx@test.com",  "112xxx@qq.com"]
```

`["zongxxx@test.com",  "112xxx@qq.com"]`，表示死锁的收件人，此处必须用双引号（钉钉不需要配置，直接推送到群组里面了）

如下图：
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/db_config_3.png)

邮件推送：

```text
业务主机：
时间：2018年9月10日 14:22
线程ID：1890
事务运行时间：34s
用户：root
IP：
库名：tt
表名：pp11
索引：PRIMARY
锁定类型：RECORD
锁定模式：X
等待：w
是否回滚： 否
查询：
delete from pp11 where id=3


业务主机：
时间：2018年9月10日 14:22
线程ID：1892
事务运行时间：25s
用户：yops
IP：
库名：tt
表名：pp11
索引：PRIMARY
锁定类型：RECORD
锁定模式：X
等待：w
是否回滚： 是
查询：

delete from pp11 where id=2
```

钉钉推送：

```text
【警告 ◕﹏◕，探测到新的死锁记录，探测时间：2018-08-13 19:03:25】

## 死锁记录1 ##:
主机：192.168.203.16
时间: 2018-08-13 19:00:14+00:00
线程ID: 434843067
事务ID: 0
事务激活时间: 1
用户名: incep_user
主机名: 
IP: 192.168.0.200
库名: test_sms
表名: sms_reques
发生死锁的索引: PRIMARY
锁类型: RECORD
锁模式: S
请求锁: w
是否回滚: 否
查询: INSERT LOW_PRIORITY IGNORE ...

主机：192.168.203.16
时间: 2018-08-13 19:00:14+00:00
线程ID: 434843600
事务ID: 0
事务激活时间: 1
用户名: sms
主机名: 
IP: 192.168.203.12
库名: test_sms
表名: _sms_reques 
发生死锁的索引: 
锁类型: TABLE
锁模式: A
请求锁: w
是否回滚: 是
查询: REPLACE INTO `beep....

@所有人 
```