## 用户登录认证
YaSQL支持2种用户认证方式
- 通过系统后台创建的本地用户
- 集成LDAP（直接对接企业账号）

> 如果使用LDAP的认证形式，前台页面的修改密码功能将不起作用。需要您自己开发对接LDAP的密码修改的接口

## 如何集成LDAP ？
> 每个公司的结构不一样，请根据自己公司的进行配置，下面举个例子

假设当前的LDAP结构层级如下：
- DC=test,DC=com
  - CN=accounts
    - CN=users
      - CN=devops
      - CN=zhangshan
      - CN=lisi

### OpenLDAP配置
> yasql/config.py
```python
LDAP_SUPPORT = {
    'enable': True,  # 为True启用LDAP，为False禁用LDAP
    'config': {
        'AUTH_LDAP_SERVER_URI': "ldap://ldapxx.xxx.com:389",
        'AUTH_LDAP_ALWAYS_UPDATE_USER': True,
        'AUTH_LDAP_BIND_DN': "cn=devops,cn=users,cn=accounts,dc=test,dc=com",  # 用户，绝对路径
        'AUTH_LDAP_BIND_PASSWORD': '123.com',  # 密码
        'AUTH_LDAP_USER_SEARCH': LDAPSearch("cn=users,cn=accounts,dc=test,dc=com", ldap.SCOPE_SUBTREE, "(uid=%(user)s)"),
        # 用户映射，key为系统表字段，value为ldap字段
        # 请根据自己公司的ldap配置调整value部分（username/mail/givenName/mobile）
        'AUTH_LDAP_USER_ATTR_MAP': {
            'username': 'username',
            'email': 'mail',
            'displayname': 'givenName',
            'mobile': 'mobile'
        }
    }
}
```

### Windows活动目录配置
> yasql/config.py

> (uid=%(user)s) 需要改为 (sAMAccountName=%(user)s)

```python
LDAP_SUPPORT = {
    'enable': True,  # 为True启用LDAP，为False禁用LDAP
    'config': {
        'AUTH_LDAP_SERVER_URI': "ldap://ldapxx.xxx.com:389",
        'AUTH_LDAP_ALWAYS_UPDATE_USER': True,
        'AUTH_LDAP_BIND_DN': "cn=devops,cn=users,cn=accounts,dc=test,dc=com",  # 用户，绝对路径
        'AUTH_LDAP_BIND_PASSWORD': '123.com',  # 密码
        'AUTH_LDAP_USER_SEARCH': LDAPSearch("cn=users,cn=accounts,dc=test,dc=com", ldap.SCOPE_SUBTREE, "(sAMAccountName=%(user)s)"),
        # 用户映射，key为系统表字段，value为ldap字段
        # 请根据自己公司的ldap配置调整value部分（username/mail/givenName/mobile）
        'AUTH_LDAP_USER_ATTR_MAP': {
            'username': 'username',
            'email': 'mail',
            'displayname': 'givenName',
            'mobile': 'mobile'
        }
    }
}
```

最后重启服务即可