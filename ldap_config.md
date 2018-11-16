## 配置用户登陆认证
支持两种认证方式：

* 后台创建账户

* 配置LDAP或windows域

TIPS：

修改密码功能，只对后台创建的账户有效，不支持LDAP或windows域的方式

#### 1. 后台创建账户
使用admin / 1234.com登陆后台，手动创建用户即可，创建完用户后，该用户登陆后，可自行修改密码

#### 2. 配置LDAP或windows域

vim /data/web/sqlaudit/sqlaudit/settings.py

##### 启用LDAP或windows域支持
```python
# 取消'django_auth_ldap.backend.LDAPBackend'的注释
# 取消注释后，如下：
AUTHENTICATION_BACKENDS = [
    'django_auth_ldap.backend.LDAPBackend',
    'django.contrib.auth.backends.ModelBackend',
]

##### 如果你公司是openldap，请按照如下方式配置



##### 如果你公司是windows域，请按照如下方式配置


```

```python
cd /data/web/sqlaudit/sqlaudit/
vim 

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
