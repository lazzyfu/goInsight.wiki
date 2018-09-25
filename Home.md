# 安装部署

为了便于大家的使用，减去安装部署，调试的工作量，我已经将其打包成了一个docker容器(可以理解成docker虚拟机)。

## 后台地址以及账号密码

* 默认域名为：http://sqlaudit.example.com
* 前台地址：http://sqlaudit.example.com
* 后台地址：http://sqlaudit.example.com/admin
* 后台默认账户：admin
* 后台默认账户密码：1234.com

```text
内置mysql账号：root / 123.com
```

## 部署

**step1**：拉取docker镜像

```bash
docker pull lazzyfu/sqlaudit
或者：
docker pull registry.docker-cn.com/lazzyfu/sqlaudit:latest
```

**step2**：启动容器

执行`docker images`找出刚拉取的容器image id，假设为：0a2b9265372d

启动容器（80端口为外部端口，8000为docker内部服务端口，8000端口不可改变）
```bash
docker run -itd -p 80:8000 --name=sqlaudit 0a2b9265372d /bin/bash
```

登入容器，执行`docker ps -a`获取刚启动容器的id，假设为：a8ca385bc290
```bash
docker exec -it a8ca385bc290 /bin/bash
```

**step3**：配置域名

将域名修改为自己自定义的域名

```bash
vim /etc/nginx/conf.d/nginx.conf

# 将server_name修改成自己的域名
server_name sqlaudit.example.com;
```

**step4**：配置用户认证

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

**step5**：依次启动服务
```bash
# 启动mysql服务
chown -R mysql:mysql /var/lib/mysql
service mysql restart

# 启动redis
service redis restart

# 启动uwsgi服务
uwsgi --ini /etc/nginx/conf.d/sqlaudit_uwsgi.ini

# 启动asgi服务
cd /data/web/sqlaudit
nohup daphne -b 0.0.0.0 -p 8001 -v2 sqlaudit.asgi:application --access-log=/var/log/daphnei.log &

# 启动nginx
service nginx restart

# 启动celery
/etc/init.d/celeryd restart

# 启动本地sshd服务
service sshd start

# 启动inception
nohup /opt/inception/bin/Inception --defaults-file=/etc/inception.cnf &
```

访问：`http://sqlaudit.example.com`，看是否可以打开页面

访问：`http://sqlaudit.example.com/admin`，输入：用户名：`admin`，密码：`1234.com` 看是否可以登录


**下一步：请移步 [初始化环境](https://github.com/lazzyfu/AuditSQL/wiki/environment)**

## 调试

每次修改项目配置文件后，需重启如下服务，否则不生效

执行`ps -ef |grep uwsgi`找出uwsgi的父id，然后kill掉，假设为：1322
```bash
kill -3 1322
uwsgi --ini /etc/nginx/conf.d/sqlaudit_uwsgi.ini
service nginx restart
```

## 升级（修复bug、优化、增加新功能）

```bash
cd /data/web/sqlaudit

# 拉取最新的master代码
git pull

# 同步新的表结构（有可能有新的表结构）
python manage.py makemigrations --merge
python manage.py migrate

# 同步新的html文件（有可能有新的html文件）
python manage.py collectstatic

# 同步新的pip包（有可能有新的安装依赖包）
pip install -r requirements.txt
```

最后，重启相关服务（uwsgi、nginx、celeryd）