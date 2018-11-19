## 配置用户登陆认证
支持两种认证方式：

* 后台创建账户

* 配置LDAP或windows域

TIPS：

修改密码功能，只对后台创建的账户有效，不支持LDAP或windows域的方式

#### 方式一. 后台创建账户
使用admin / 1234.com登陆后台，手动创建用户即可，创建完用户后，该用户登陆后，可自行修改密码

#### 方式二. 配置LDAP或windows域

vim /data/web/sqlaudit/sqlaudit/settings.py

##### * 启用LDAP或windows域支持
```python
# 取消'django_auth_ldap.backend.LDAPBackend'的注释
# 取消注释后，如下：
AUTHENTICATION_BACKENDS = [
    'django_auth_ldap.backend.LDAPBackend',
    'django.contrib.auth.backends.ModelBackend',
]
```


假设贵公司的活动目录或者LDAP结构如下：
- DC=test,DC=com
  - CN=accounts
    - CN=users
      - CN=devops
      - CN=zhangshan
      - CN=lisi

##### * 如果你公司是openldap，请按照如下方式配置

```python
# 指定LDAP服务器的地址
AUTH_LDAP_SERVER_URI = "ldap://ldap.tt.com:389"
AUTH_LDAP_ALWAYS_UPDATE_USER = True
# 指定LDAP认证的用户
# 请指定该用户的绝对路径
AUTH_LDAP_BIND_DN = "cn=devops,cn=users,cn=accounts,dc=test,dc=com"
# 指定LDAP认证的用户的密码
AUTH_LDAP_BIND_PASSWORD = "123.com"
# 指定LDAP搜索用户的范围，前台登陆的用户必须在该范围内，才能登陆
AUTH_LDAP_USER_SEARCH = LDAPSearch("cn=users,cn=accounts,dc=test,dc=com", ldap.SCOPE_SUBTREE, "(uid=%(user)s)")
# 配置字段映射
# {key:value}，
# key：Django内置字段，不要修改
# value：LDAP用户字段，按照实际进行修改
AUTH_LDAP_USER_ATTR_MAP = {"username": "cn", 'email': 'mail', "displayname": 'givenName', 'mobile': 'mobile'}
```


##### * 如果你公司是windows域，请按照如下方式配置
```python
# 指定LDAP服务器的地址
AUTH_LDAP_SERVER_URI = "ldap://ldap.tt.com:389"
AUTH_LDAP_ALWAYS_UPDATE_USER = True
# 指定LDAP认证的用户
# 请指定该用户的绝对路径
AUTH_LDAP_BIND_DN = "cn=devops,cn=users,cn=accounts,dc=test,dc=com"
# 指定LDAP认证的用户的密码
AUTH_LDAP_BIND_PASSWORD = "123.com"
# 指定LDAP搜索用户的范围，前台登陆的用户必须在该范围内，才能登陆
AUTH_LDAP_USER_SEARCH = LDAPSearch("cn=users,cn=accounts,dc=test,dc=com", ldap.SCOPE_SUBTREE, "(sAMAccountName=%(user)s)")
# 配置字段映射
# {key:value}，
# key：Django内置字段，不要修改
# value：LDAP用户字段，按照实际进行修改
# mobile：钉钉推送可以直接@该用户
# email：邮件推送使用
AUTH_LDAP_USER_ATTR_MAP = {"username": "cn", 'email': 'mail', "displayname": 'givenName', 'mobile': 'mobile'}
```

最后重启uwsgi服务：

supervisorctl restart uwsgi