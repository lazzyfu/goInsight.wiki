## 用户权限配置

#### * 用户角色：
描述：用来表示一个用户当前的角色，如：开发、DBA、Leader。每个角色可以绑定多个权限，拥有该角色的用户，继承该角色的权限。一个角色可以分配给多个用户，但是一个用户不能有多个角色

默认角色有：开发、DBA、Leader，可自行修改

#### * 默认权限：
SQL工单提交权限：能够提交工单，一般分配给开发角色

SQL工单审核权限：工单审核权限，一般分配给Leader

SQL工单执行权限：工单的执行权限，一般分配至DBA

#### * 截图

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/user_roles_config_1.png)

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/user_roles_config_2.png)

#### * 配置

1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`用户管理` --> `角色` --> `增加 角色` ，根据自己的需求进行修改或增加
