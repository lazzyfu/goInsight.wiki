介绍
---------
该系统支持：
1. 管理员自己创建用户登录

2. 集成ldap认证登录


### 没有LDAP环境
部分同学的公司可能没有域或ldap环境，这是就需要手动创建用户，分配给开发人员使用
该系统支持自行创建用户，请按照如下操作：

```python
# 编辑配置文件
# 注释'django_auth_ldap.backend.LDAPBackend'，其他的都不用管
# 表示不使用ldap认证
vim settings.py

# Enable ldap backend support
AUTHENTICATION_BACKENDS = [
    #'django_auth_ldap.backend.LDAPBackend',
    'django.contrib.auth.backends.ModelBackend',
]

```

重启相关服务即可

### 有ldap或域环境的
配置完成ldap后，直接使用ldap即可直接登录审核系统，默认分配角色为：开发，同时继承角色`开发`的所有权限

登录的用户自动激活、分配权限、无需管理员进行复杂的操作

登录的用户，默认不能访问生产环境的数据库，需要后台管理员进行权限绑定

后台地址：
```text
http://your.domain.com/admin

默认用户名：admin

密码：1234.com
```