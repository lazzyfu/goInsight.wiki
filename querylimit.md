MySQL查询提供了线上环境的查询功能，可以给指定的开发分配不同的库表权限

### 支持的权限级别：
表级：查询权限可以控制到每个数据库实例的表级

### 实现原理：
系统会自动为每个系统后台存在的用户在本地数据库（django setting.py里面配置的MySQL）创建相应的mysql账号，并设置一个复杂的密码。同时系统会为后台配置为「查询」的MySQL主机自动生成表级的规则链，比如表a1a，链名为：测试202-aa-a1a

### 为用户配置规则组：
通过创建规则组，将用户绑定到不通的规则组，即可实现用户对不同表的查询权限。后台管理员登陆后台，在规则组进行配置即可。

每一个规则链都会生成对应的表级权限，对应的语句分别为：
```bash
当规则移入时，生成：grant语句
grant select on table $db.$table to $user;
当规则移除时，生成：revoke语句
revoke select on table $db.$table from $user;
```

### 为什么没有基于列实现权限控制：
这个是可以的，但是列的授权，每一个字段都会生成一条grant语句，将会导致授权期间数据库锁定，成本较高。一般来说核心列公司程序都会进行脱敏。

### 配置：
首先需要在MySQL配置里面添加类型为：「查询_只读」或者「查询_读写」的主机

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