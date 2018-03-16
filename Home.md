# Inception配置
inception配置文件：/etc/inception.cnf

可以根据自己的需求进行修改，完成后，重启inception服务即可

# 后台功能
## 添加审核的数据库账号
登陆后台http://auditsql.example.com/admin --> 首页 --> Inception配置 -->  Inception数据库账号配置

目标数据库账号权限设置：
 - 线下数据库：至少需要super/create/alter/update/insert/delete/select/replication client/replication slave权限
 - 线上数据库：需要select/insert/update/delete权限即可

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/incep_1.png)

## 权限控制
- 项目分组：描述一个项目，如果一个用户想访问该项目内的记录、联系人、inception主机等，必须加入到对应的项目组
- 用户账户：用户信息保存的地方
- 用户角色，描述一个用户的当前角色，如：该用户的角色为：DBA
  - 默认的角色
    - Leader：具有线上工单的审批权限
    - DBA：具有线上工单的执行回复权限
    - Developer：开发
- 联系人：用于线上审核时，可抄送的人员信息

## 账号配置：

以用户账户配置举例，如图：

![用户账户列表](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/user-1.png)

![用户账户详情](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/user-2.png)

## 配置表结构变更E-Mail通知

只要监控库的表结构发生变动，就会触发E-Mail邮件通知

如图：
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/d-1.png)

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/d-3.png)

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/d-4.png)