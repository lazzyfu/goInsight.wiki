# 系统配置

系统参数的配置，包括：推送、邮件等

## 如下图：

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/sys_config_1.png)

## 配置

1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`数据库管理` --> `系统配置` ，根据自己的需求进行修改

**注意**

配置启用邮件推送时，必须先配置邮箱账户

配置方法：

```python
vim /data/web/sqlaudit/sqlaudit/settings.py

#修改如下部分
# 邮箱设置
EMAIL_HOST = 'smtp.exmail.qq.com'
EMAIL_PORT = 465
EMAIL_HOST_USER = 'xxx@qq.com'
EMAIL_HOST_PASSWORD = 'xxx@2017'
EMAIL_FROM = "xxx@qq.com"
EMAIL_USE_SSL = True
```
然后重启uwsgi和nginx服务