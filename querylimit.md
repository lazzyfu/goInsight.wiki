首先需要在MySQL配置里面添加类型为：「查询_只读」或者「查询_读写」的主机

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/mysql_rules.png)

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/mysql_rule_group_1.png)

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/mysql_rule_group_2.png)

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