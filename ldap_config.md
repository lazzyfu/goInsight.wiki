#### 4.配置用户认证

支持两种认证方式：

1. 后台管理员自行创建授权账号登陆（默认支持）

2. 使用LDAP授权账号登陆

```python
cd /data/web/sqlaudit/sqlaudit/
vim settings.py

# 修改为自己公司的ldap服务器地址
# 取消'django_auth_ldap.backend.LDAPBackend'的注释
# Enable ldap backend support
AUTHENTICATION_BACKENDS = [
    'django_auth_ldap.backend.LDAPBackend',
    'django.contrib.auth.backends.ModelBackend',
]

# LDAP配置
# 根据公司的ldap进行配置
AUTH_LDAP_SERVER_URI = "ldap://ldap.tt.com:389"
AUTH_LDAP_ALWAYS_UPDATE_USER = True
# uid为用户名，password为该用户的密码
AUTH_LDAP_BIND_DN = "uid=devops,cn=users,cn=accounts,dc=test,dc=com"
AUTH_LDAP_BIND_PASSWORD = "123.com"
AUTH_LDAP_USER_SEARCH = LDAPSearch("ou=people,dc=tt,dc=com", ldap.SCOPE_SUBTREE, "(uid=%(user)s)")

# 下面字段必须存在，管理字段可自定义
# key:value key:django字段，value：LDAP字段
# username：用户名，email：邮箱地址，displayname：中文名或昵称
# 按照自己公司的LDAP配置字段进行修改映射
AUTH_LDAP_USER_ATTR_MAP = {"username": "username", 'email': 'mail', "displayname": 'givenName', 'mobile': 'mobile'}
```
