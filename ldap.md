LDAP用户认证配置
***
**审核系统考虑到安全及便捷等因素，目前仅支持LDAP的形式进行用户认证和登陆**

**ldap的用户直接登录即可，登陆后，默认会被分配角色：开发，集成开发角色的相关权限**

vim settings.py

```python
# ldap配置
# 根据公司的ldap进行
# ldap服务器的地址
AUTH_LDAP_SERVER_URI = "ldap://192.168.200.1"
# 是否启用tls加密，一般不需要，不支持的话，可能无法访问
# AUTH_LDAP_START_TLS = True
AUTH_LDAP_ALWAYS_UPDATE_USER = True

# 指定ldap服务器bind dn，uid为：用户名
AUTH_LDAP_BIND_DN = "uid=devops,cn=users,cn=accounts,dc=test,dc=com"
# uid用户对应的密码
AUTH_LDAP_BIND_PASSWORD = "devops123.com"
AUTH_LDAP_USER_SEARCH = LDAPSearch("cn=accounts,dc=test,dc=com", ldap.SCOPE_SUBTREE, "(uid=%(user)s)")

# 下面字段必须存在，管理字段可自定义
# username：用户名，email：邮箱地址，displayname：对应的昵称或中文名
# username，email，displayname为审核系统数据库表字段
# username, email, givenName为LDAP服务器的字段
# 按照自己公司的ldap字段进行修改映射
AUTH_LDAP_USER_ATTR_MAP = {"username": "username", 'email': 'mail', "displayname": 'givenName'}

# 若需要调试ldap，不注释下面代码
# logger = logging.getLogger('django_auth_ldap')
# logger.addHandler(logging.StreamHandler())
# logger.setLevel(logging.DEBUG)
```