## 配置用户登陆认证
系统支持两种认证方式：
- 后台自建账户
- 集成LDAP

提示：

修改密码功能，只对后台创建的账户有效，不支持LDAP的认证方式（若支持，可自行实现）

## 自建账号

使用默认的账号admin / 1234.com登陆后台，手动创建用户即可。

创建完成后该用户即可在前台页面登陆，登录后在个人详情页可自行修改密码


## 集成LDAP认证或windows域

假设贵公司的活动目录或者LDAP结构如下：
- DC=test,DC=com
  - CN=accounts
    - CN=users
      - CN=devops
      - CN=zhangshan
      - CN=lisi

**编辑文件**

vim /data/web/opsql/config/config.py


```python
# 启用LDAP
# LDAP配置如下，请按照自己公司的LDAP配置进行更正
LDAP_SUPPORT = {
    'enable': True,  # 为True启用LDAP，为False禁用LDAP
    'config': {
        'AUTH_LDAP_SERVER_URI': "ldap://ldapxx.xxx.com:389",
        'AUTH_LDAP_ALWAYS_UPDATE_USER': True,
        'AUTH_LDAP_BIND_DN': "cn=devops,cn=users,cn=accounts,dc=test,dc=com",  # 用户，绝对路径
        'AUTH_LDAP_BIND_PASSWORD': '123.com',  # 密码
        'AUTH_LDAP_USER_SEARCH': LDAPSearch("cn=users,cn=accounts,dc=test,dc=com", ldap.SCOPE_SUBTREE, "(uid=%(user)s)"),
        # 用户映射，key为系统表字段，value为ldap字段
        'AUTH_LDAP_USER_ATTR_MAP': {'username': 'username',
                                    'email': 'mail',
                                    'displayname': 'givenName',
                                    'mobile': 'mobile'}
    }
}

# 如果是windows的活动目录
# (uid=%(user)s) 需要改为 (sAMAccountName=%(user)s)
LDAP_SUPPORT = {
    'enable': True,  # 为True启用LDAP，为False禁用LDAP
    'config': {
        'AUTH_LDAP_SERVER_URI': "ldap://ldapxx.xxx.com:389",
        'AUTH_LDAP_ALWAYS_UPDATE_USER': True,
        'AUTH_LDAP_BIND_DN': "cn=devops,cn=users,cn=accounts,dc=test,dc=com",  # 用户，绝对路径
        'AUTH_LDAP_BIND_PASSWORD': '123.com',  # 密码
        'AUTH_LDAP_USER_SEARCH': LDAPSearch("cn=users,cn=accounts,dc=test,dc=com", ldap.SCOPE_SUBTREE, "(sAMAccountName=%(user)s)"),
        # 用户映射，key为系统表字段，value为ldap字段
        'AUTH_LDAP_USER_ATTR_MAP': {'username': 'username',
                                    'email': 'mail',
                                    'displayname': 'givenName',
                                    'mobile': 'mobile'}
    }
}
```

最后重启uwsgi服务：

supervisorctl restart uwsgi