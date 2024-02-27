# 数据查询
> [!WARNING]
> 注意变更操作请使用`DDL/DML`工单

## 介绍
查询权限功能为研发、运营、产品等人员提供统一的数据查询能力，该功能仅支持数据查询功能，不支持增删改操作，同时系统也会对语句类型进行拦截过滤，避免误操作。

系统通过表`insight_das_allowed_operations`对用户输入的语句类型进行判断和拦截，内置65种语句类型。系统默认启用`SELECT/UNION/DESC/USE/Explain/SHOW`操作，如果您需要启用更多的支持，请更新表`insight_das_allowed_operations`对应记录的`is_enable=1`。

## 前置条件
在配置目标数据库之前，请确保您在`config.yaml`配置文件中正确设置了数据库的访问账号，且当前goinsight应用能通过该账户访问目标数据库。

```
remotedb:
  username: "xxx"
  password: "xxx"  
```

## 配置数据库实例
> 建议配置数据库实例为备库，避免用户查询影响主库业务

### 新增数据库实例
以管理员身份登录系统，选择：`Admin` -> `系统配置` -> `数据库实例配置`，点击新增，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/01b019d2-2007-4ca0-9e77-f40812f0c414)

![image](https://github.com/lazzyfu/goInsight/assets/14190782/f1aaf5df-2002-42e5-ad93-43d070431b35)


### 等待库元数据同步完成
请先等待新增加DB实例的元数据同步完成，定时任务在`config.yaml`里面配置，最短可配置1分钟级别。同步的库元信息会存储在表`insight_db_schemas`里面，这里只存储库名。

默认每5分钟同步一次。
```
crontab:
  sync_db_metas: "*/5 * * * *" # 每5分钟同步一次远程数据库库表元数据到本地数据库
```
## 用户授权
### 给用户授权库级访问权限
> 前提是元数据已经同步完成

以管理员身份登录系统，选择：`Admin` -> `系统配置` -> `数据查询权限配置`。

这里我们给用户`zhangsan`授权访问`test`库访问权限，不指定表名，`zhangsan`默认有当前库所有表的查询权限，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/410cc8b1-bd07-413a-b748-c11331091df9)

![image](https://github.com/lazzyfu/goInsight/assets/14190782/9edf5ff3-ab32-46e0-9303-54d409a7e7d0)

### 给用户授权表级访问权限
如果您想对用户`zhangsan`限制指定表的访问权限，您可以点击当前库名，进行表的详情页面进行控制，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/e29d07c9-c3f2-4434-a926-692f7ebf816b)

![image](https://github.com/lazzyfu/goInsight/assets/14190782/8fa3a344-d595-4da6-8f4e-a6681cf3d2f6)

## 用户访问
权限开通完成后，用户`zhangsan`登录系统，点击左侧导航栏`数据查询`，可以看到自己新开通的权限，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/dfc49705-ee59-460b-9941-a90905a754b1)

![image](https://github.com/lazzyfu/goInsight/assets/14190782/e28dff26-2094-479d-a322-03f1363ba075)

## 执行查询
> [!TIP]
> 更多功能请自行探索

![image](https://github.com/lazzyfu/goInsight/assets/14190782/4f4b0e74-33e4-4a7e-bfe6-e660b6fe5897)

鼠标右击表名，可查看表结构，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/c6f7cee4-7e1b-43a4-a96b-254c76ab17cb)

![image](https://github.com/lazzyfu/goInsight/assets/14190782/230c69b5-0d97-416f-a851-0bc37a8d45ea)


