# 配置数据库实例
## 介绍

数据库实例用于系统`工单`和`数据查询`功能使用，使用这2项服务前，需要管理员正确配置对应数据库实例信息，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/7ea5bda5-d407-49ad-aff3-34f94e8f2c3b)

其中用途分为`工单`和`查询`两项，`工单`用途的实例为用户提交`DDL/DML工单`使用，`查询`用途的实例为用户提供`数据查询`使用。

## 配置用于访问数据库的账号
### 配置账号
在配置目标数据库之前，请确保您在`config.yaml`配置文件中正确设置了数据库的访问账号，且当前goinsight应用能通过该账户访问目标数据库。

> [!WARNING]
> 请保管好账号，不要泄露，否则可能会导致安全风险。

下面账号提供给`工单`和`数据查询`使用。

```
remotedb:
  username: "goinsight_rw"        # 建议您更换账号
  password: "goinsight@1234.Com"  # 建议您更换为复杂的密码
```

### 远程数据库创建账号
> 需要在用途为`工单`和`查询`的远程数据库实例上创建访问账号

```sql
# 创建用户
create user 'goinsight_rw'@'%' identified by '复杂的密码';

# 'goinsight_rw'@'%'中的建议您更换为goinsight服务所在的主机地址
grant select,insert,update,delete,Alter,Create,Create view,Drop,Index,Replication slave on *.* to 'goinsight_rw'@'%';

# 刷新权限（可不执行）
flush privileges;
```

## 配置实例
> 请确保已经在用途为`工单`和`查询`的远程数据库实例上创建了访问账号，并设置了正确权限

以管理员身份登录系统，`Admin` -> `系统配置` -> `数据库实例配置`，您可以新建编辑，删除。

## 元数据同步
实例配置完成后，库表元数据默认每5分钟同步一次，定时任务在`config.yaml`里面配置，最短可配置1分钟级别。同步的库元信息会存储在表`insight_db_schemas`里面，这里只存储库名。

```
crontab:
  sync_db_metas: "*/5 * * * *" # 每5分钟同步一次远程数据库库表元数据到本地数据库
```
