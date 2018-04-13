### 账号信息
***

该功能会自动读取 _后台_ --> _首页_ --> _系统配置_ --> _数据库连接账号_ 的信息。由于提供账号管理和授权功能，因此，需要该账户具有创建用户和with grant option权限。

**这些需要with grant option权限的账号如下图：**
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/mysql_user_manager/user_manager_grant.png)

### 功能
* 提供指定数据库账号信息的预览，包括：用户、权限、密码过期等
* 提供新建用户操作（新建user@host）
* 提供新建主机操作（新建user@host中的host）
* 提供修改权限操作（修改user@host的权限）
* 提供指定账户保护功能（保护user@host中的user，包括host）
* 删除主机（删除user@host）

**账号管理界面预览：**
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/mysql_user_manager/user_manager_preview.png)

**搜索功能（输入搜索内容，点击enter回车键进行搜索）**
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/mysql_user_manager/user_manager_search.png)

**新建用户功能**
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/mysql_user_manager/user_manager_new_user.png)

**新建主机功能**
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/mysql_user_manager/user_manager_new_host.png)

**修改权限功能**
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/mysql_user_manager/user_manager_modify_priv.png)

**删除主机功能**
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/mysql_user_manager/user_manager_delete_host.png)

**指定保护的用户(后台操作)**
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/mysql_user_manager/user_manager_protection_user.png)

**保护用户操作**
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/mysql_user_manager/user_manager_protection_user_show.png)