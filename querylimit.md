MySQL查询提供了线上环境的查询功能，可以给指定的开发分配不同的库表权限

支持的权限级别：

库级、表级

实现原理：

系统会自动为每个用户在本地的数据库创建一个数据库用户，并配置一个复杂的密码。同时系统会将后台配置为「查询」的主机自动生成表级的规则链

管理员只需要在规则组进行分组配置即可实现权限控制。

当规则移入时，生成：grant语句

当规则移除时，生成：revoke语句

为什么没有基于列实现权限控制：

这个是可以的，但是列的授权，数量巨大，将会导致授权期间数据库锁定，成本较高。一般来说核心列公司程序都会进行脱敏。


首先需要在MySQL配置里面添加类型为：「查询_只读」或者「查询_读写」的主机

配置如图：

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/mysql_rules.png)

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/mysql_rule_group_1.png)

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/mysql_rule_group_2.png)

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/query-1.png)

# 自定义mysql查询limit支持

1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`数据库管理` --> `系统配置` --> `查询limit限制` 
```text
将值进行修改：default=100,max=200
只修改100和200部分，其他保持不变（系统使用）
```

**说明**
1. 在sql语句查询时，未加limit限制，默认会限制输出limit 100

2. 在sql查询时，加了limit 1000时，sql语句会被强制重写为：limit 200 

3. 为保证数据安全，不支持limit N offset N语法，强制重写为：limit N