### 权限系统
***

### 项目分组
**包括**：
- 用户账户
- 联系人
- 数据库连接账号

**说明**：
每个项目组直接互相隔离，一个用户/联系人/数据库连接账号可以同时属于多个项目组

### 角色权限
提供了8个用户角色权限：
- 提交审核权限
- 审批权限
- 执行权限
- 数据导出权限
- 数据库账号查看权限
- 数据库账号编辑权限
- 定时任务查看权限
- 定时任务编辑权限

如图：
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/role_permission.png)

### 用户角色
可自定义用户角色名称，用户角色关联角色权限以及用于描述一个用户的角色，如：zhangsan用户的角色是DBA

一个用户角色可以配置多个角色权限

如图：
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/user_roles.png)