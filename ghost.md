# 配置gh-ost

[gh-ost官方地址](https://github.com/github/gh-ost)：https://github.com/github/gh-ost

本系统集成了gh-ost操作，提供了更多的改表选择，对于超大表，解决了pt-osc带来的死锁问题

## 如何启用gh-ost（默认已启用）

1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`数据库管理` --> `系统配置` --> `启用gh-ost` ，根据自己的需求进行修改

## gh-ost系统内置参数
```python
# 非阿里云rds
ghost_cmd = f"gh-ost {user_args} " \
   f"--user={self.user} --password=\"{self.password}\" --host={self.host} --port={self.port} " \
   f"--database=\"{self.database}\" --table=\"{table}\" --alter=\"{value}\" --execute"

# 阿里云rds
ghost_cmd = f"gh-ost {user_args} " \
   f"--user={self.user} --password=\"{self.password}\" --host={self.host} --port={self.port} " \
   f"--assume-master-host={self.host}:{self.port} --aliyun-rds " \
   f"--database=\"{self.database}\" --table=\"{table}\" --alter=\"{value}\" --execute"
```

内置参数是系统已经集成了的gh-ost的参数，不需要在后台进行再次配置，否则会报错

## 配置gh-ost参数

你可以绑定除了上述内置参数外的所有gh-ost可用的参数，绑定方式（使用`--`形式，如：`--allow-on-master`）：

--allow-on-master --assume-rbr --aliyun-rds --initially-drop-ghost-table --initially-drop-old-table

如图：

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/ghost_config.png)

## gh-ost支持的功能

1.支持暂停任务

2.支持恢复任务

3.支持终止任务

## 小技巧

gh-ost使用hook，可以避免唯一索引的问题：Is it possible to add a UNIQUE KEY?

配置参数：
```bash
--allow-on-master --assume-rbr --initially-drop-ghost-table --initially-drop-old-table  -exact-rowcount --concurrent-rowcount=false --hooks-path=/tmp/hook
```

https://github.com/github/gh-ost/blob/master/doc/questions.md

如果出现行数不匹配，就退出rename操作

```bash
mkdir /tmp/hook

vim gh-ost-on-rowcount-complete-hook
####################################
#!/bin/bash

echo "$(date '+%F %T') rowcount-complete schema:$GH_OST_DATABASE_NAME.$GH_OST_TABLE_NAME before_row:$GH_OST_ESTIMATED_ROWS"
echo "$GH_OST_ESTIMATED_ROWS" > /tmp/$GH_OST_DATABASE_NAME.$GH_OST_TABLE_NAME.txt
####################################

vim gh-ost-on-row-copy-complete-hook
####################################
```bash
#!/bin/bash
#!/bin/bash

echo "时间: $(date '+%F %T') 库表: $GH_OST_DATABASE_NAME.$GH_OST_TABLE_NAME 预计总行数: $GH_OST_ESTIMATED_ROWS 拷贝总行数: $GH_OST_COPIED_ROWS"

if [[ `cat /tmp/$GH_OST_DATABASE_NAME.$GH_OST_TABLE_NAME.txt` -gt $GH_OST_COPIED_ROWS ]];then
  echo '拷贝总行数不匹配，修改失败，退出.'
  sleep 5
  exit -1
fi
```

# 给执行权限
chmod +x /tmp/hook/*
####################################

在后台编辑gh-ost，增加如下参数：

**--hooks-path=/tmp/hook --exact-rowcount**

例如：加非法的唯一索引的gh-ost执行输出：
```text
2018/10/12 16:10:09 binlogsyncer.go:79: [0;37m[info] create BinlogSyncer with config {99999 mysql 10.10.1.202 3306 yops false false }[0m.
2018/10/12 16:10:09 binlogsyncer.go:246: [0;37m[info] begin to sync binlog from position (mysql-bin.000007, 794831082)[0m.
2018/10/12 16:10:09 binlogsyncer.go:139: [0;37m[info] register slave for master server 10.10.1.202:3306[0m.
2018/10/12 16:10:09 binlogsyncer.go:573: [0;37m[info] rotate to (mysql-bin.000007, 794831082)[0m.
# Migrating `aa`.`b_broker_bills_alipay`; Ghost table is `aa`.`_b_b_alipay_gho`.
# Migrating 10.10.1.202:3306; inspecting 10.10.1.202:3306; executing on localhost.
# Migration started at Fri Oct 12 16:10:08 +0800 2018.
# chunk-size: 1500; max-lag-millis: 1500ms; dml-batch-size: 10; max-load: ; critical-load: ; nice-ratio: 0.000000.
# throttle-additional-flag-file: /tmp/gh-ost.throttle .
# Serving on unix socket: /tmp/gh-ost.aa._b_b_alipay_gho.sock.
Copy: 0/28996 0.0%; Applied: 0; Backlog: 0/1000; Time: 1s(total), 0s(copy); streamer: mysql-bin.000007:794834062; State: migrating; ETA: N/A.
2018-10-12 16:10:10 rowcount-complete schema:aa.b_b_alipay_ghobefore_row:29493.
.
Copy: 0/29493 0.0%; Applied: 0; Backlog: 0/1000; Time: 2s(total), 1s(copy); streamer: mysql-bin.000007:794838520; State: migrating; ETA: N/A.
Copy: 1/29493 0.0%; Applied: 0; Backlog: 0/1000; Time: 3s(total), 2s(copy); streamer: mysql-bin.000007:794843633; State: migrating; ETA: N/A.
Copy: 1/1 100.0%; Applied: 0; Backlog: 0/1000; Time: 4s(total), 2s(copy); streamer: mysql-bin.000007:794848088; State: migrating; ETA: due.
Copy: 1/1 100.0%; Applied: 0; Backlog: 0/1000; Time: 5s(total), 2s(copy); streamer: mysql-bin.000007:794852543; State: migrating; ETA: due.
时间: 2018-10-12 16:10:13 库表: aa.b_b_alipay_gho预计总行数: 29493 拷贝总行数: 1.
拷贝总行数不匹配，修改失败，退出..
```