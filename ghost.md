# 配置gh-ost

[gh-ost官方地址](https://github.com/github/gh-ost)：https://github.com/github/gh-ost

本系统集成了gh-ost操作，提供了更多的改表选择，对于超大表，解决了pt-osc带来的死锁问题

## 如何启用gh-ost（默认已启用）

1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`数据库管理` --> `系统配置` --> `启用gh-ost` ，根据自己的需求进行修改

## gh-ost系统内置参数
```bash
--user=xxx
--password=xxx
--host=xxx
--port=xxx
--assume-master-host=xxx
--database=xxx
--table=xxx
--alter=xxx
--execute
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

