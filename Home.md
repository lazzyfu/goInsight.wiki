## 用户登录认证
YaSQL支持2种用户认证方式
- 通过系统后台创建的本地用户
- 集成LDAP（直接对接企业账号）

> 如果使用LDAP的认证形式，前台页面的修改密码功能将不起作用。需要您自己开发对接LDAP的密码修改的接口

## 如何集成LDAP ？
> 每个公司的结构不一样，请根据自己公司的LDAP结构进行配置

### 例子
LDAP结构层级如下：
<img src="https://github.com/lazzyfu/YaSQL/blob/master/example_pic/ldap.png" alt="" align=center />


#### OpenLDAP配置
> yasql/config.py
```python
# 启用LDAP
# LDAP配置如下，请按照自己公司的LDAP配置进行更正
LDAP_SUPPORT = {
    'enable': True,  # 为True启用LDAP，为False禁用LDAP
    'config': {
        'AUTH_LDAP_SERVER_URI': "ldap://192.168.3.221:389",       # ldap地址
        'AUTH_LDAP_BIND_DN': "uid=lisi,ou=people,dc=fzf,dc=com",  # 用于登录ldap的用户
        'AUTH_LDAP_BIND_PASSWORD': '1234.com',                    # uid=lisi的密码
        'AUTH_LDAP_USER_SEARCH': LDAPSearch(                      # ldap用户搜索目录，允许ou=people目录下的用户登录
            "ou=people,dc=fzf,dc=com", ldap.SCOPE_SUBTREE, "(uid=%(user)s)"
        ),
        # 用户属性映射(key:value) 
        # key为系统表字段，value为ldap字段(value部分对齐自己公司的ldap属性)
        'AUTH_LDAP_USER_ATTR_MAP': {
            'username': 'uid',
            'displayname': 'description',
            'email': 'email',
            'mobile': 'phone',
            'department': 'department'
        },
        'AUTH_LDAP_ALWAYS_UPDATE_USER': True,
        'AUTH_LDAP_START_TLS': False                            # 是否启用tls
    }
}
```

#### Windows活动目录配置
> yasql/config.py

> (uid=%(user)s) 需要改为 (sAMAccountName=%(user)s)

```python
# 启用LDAP
# LDAP配置如下，请按照自己公司的LDAP配置进行更正
LDAP_SUPPORT = {
    'enable': True,  # 为True启用LDAP，为False禁用LDAP
    'config': {
        'AUTH_LDAP_SERVER_URI': "ldap://192.168.3.221:389",       # ldap地址
        'AUTH_LDAP_BIND_DN': "uid=lisi,ou=people,dc=fzf,dc=com",  # 用于登录ldap的用户
        'AUTH_LDAP_BIND_PASSWORD': '1234.com',                    # uid=lisi的密码
        'AUTH_LDAP_USER_SEARCH': LDAPSearch(                      # ldap用户搜索目录，允许ou=people目录下的用户登录
            "ou=people,dc=fzf,dc=com", ldap.SCOPE_SUBTREE, "(sAMAccountName=%(user)s)"
        ),
        # 用户属性映射(key:value) 
        # key为系统表字段，value为ldap字段(value部分对齐自己公司的ldap属性)
        'AUTH_LDAP_USER_ATTR_MAP': {
            'username': 'uid',
            'displayname': 'description',
            'email': 'email',
            'mobile': 'phone',
            'department': 'department'
        },
        'AUTH_LDAP_ALWAYS_UPDATE_USER': True,
        'AUTH_LDAP_START_TLS': False                            # 是否启用tls
    }
}
```

最后重启Django服务即可