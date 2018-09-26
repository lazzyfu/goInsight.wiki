# 初始化系统环境

该系统支持动态设置环境，支持自定义多个环境，用来支持适应公司业务变化带来的数据库环境变化

## 假如您有三个环境
分别为：测试环境、预发布环境、生产环境

设置如下：

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/db_envi_config_1.png)


## 假如您有两个环境
分别为：测试环境、生产环境

设置如下：

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/db_envi_config_2.png)


## 环境配置

**注意事项**：
```text
1. 生产环境（也可以叫做：线上环境等，自定义名称即可）的起始父ID必须为：0
2. 其他环境必须依次按照上面截图配置ID和父ID，下一级环境的父ID必须指向上一级的ID
```

**定义解释**：
```
1. 解决DDL工单依赖问题，DDL工单会自动提交到ID最大的环境（比如上面定义的：测试环境），通过钩子功能，自动勾到父ID对应ID的环境
2. DML工单会自动提交到父ID最小的环境（比如上面定义的：生产环境）
2. 解决数据库查询授权问题，比如上面定义的生产环境：查询默认只读，测试环境或预发布环境：查询支持读写
```

**环境配置**：

1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`数据库管理` --> `环境配置` --> `增加 环境配置`

3. 执行如下命令，同步上面设置的`环境`（因为使用了django的choice，因此此处必须执行，无论是新增或删除环境）
```bash
cd /data/web/sqlaudit
python manage.py makemigrations --merge
python manage.py migrate
```
4. 重启uwsgi服务和nginx服务（请参考`安装部署`页面如何重启）

**环境验证**：

登陆前台，可以看见如下图所示：

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/db_envi_config_3.png)
