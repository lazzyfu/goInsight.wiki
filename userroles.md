## 用户权限配置

#### * 用户角色：
1.用来表示一个用户当前的角色，如：开发、DBA、Leader

2.默认角色有：开发、DBA、Leader

3.每个角色可以绑定多个权限，拥有该角色的用户，继承该角色的权限

4.一个角色可以分配给多个用户，但是一个用户不能有多个角色


用户角色用来描述一个用户的当前角色，如：`开发、DBA、测试、产品`等角色

每个用户只能绑定一个角色，每个角色可以绑定多个权限，权限为系统默认权限，不可修改

系统默认了三个角色：`DBA、开发、Leader`，可以根据需求进行删除或重定义

**如下图**

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/user_roles_config_1.png)

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/user_roles_config_2.png)

**配置**

1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`用户管理` --> `角色` --> `增加 角色` ，根据自己的需求进行修改或增加
