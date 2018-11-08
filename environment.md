## 初始化系统环境

该系统支持动态配置『环境』，支持自定义多个环境，用来支撑公司业务变化带来的数据库环境变化

_**每套环境均可绑定多套数据库实例**_

### 假如有三个环境（也可以是2个、4个等多个环境）

- 测试环境
- 预发布环境
- 生产环境


### 环境配置

1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`数据库管理` --> `环境配置` --> `增加 环境配置`

3. 执行如下命令，同步上面设置的`环境`（因为使用了django的choice，因此此处必须执行，无论是新增或删除环境）
```bash
cd /data/web/sqlaudit
python manage.py makemigrations --merge
python manage.py migrate
```
4. 重启uwsgi服务和nginx服务（请参考`安装部署`页面如何重启）
```bash
supervisorctl restart uwsgi
service nginx restart
```

### 环境验证

登陆前台，可以看见如下图所示：

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/db_envi_config_3.png)
