安装部署
---------
为了便于大家的使用，减去安装部署，调试的工作量，我已经将其打包成了一个docker容器，欢迎大家的下载使用。该审核系统，支持批量提交、批量串行处理以及实时输出处理的进度

当然你也可以手动部署，较为麻烦，参考：
[install.txt](https://github.com/lazzyfu/AuditSQL/blob/master/deploy/install.txt)

```text
假设你配置的域名为：sqlaudit.example.com
前台地址：http://sqlaudit.example.com
后台地址：http://sqlaudit.example.com/admin
后台默认账户：admin
后台默认账户密码：1234.com
```

**简单介绍**
-----------
**目的：**

实现上线数据库变更的流程化、规范化、自动化以及查询的统一管理

**流程：**

开发选择指定的环境，提交的工单(DDL或DML)，经DBA审核通过后，由开发自行处理/核对数据

**工单：**
```text
* DDL工单：在`测试环境`进行提交，审核且执行完成后，开发自行扭转到`预发布环境`，同理，开发自行扭转到`生产环境`，即：_测试环境-->预发布环境-->生产环境_

* DML工单：开发直接在`生产环境`进行提交，审核完成后，开发自行执行和核对数据
```

**数据查询：**
```text
**生产MySQL：**

1.仅支持只读操作（select/desc/show等语法）

2.默认limit 500，支持自定义limit N，当N大于1000时，重写为limit 1000

3.为保证数据安全，不支持limit N offset N语法，该语法会被强制重写为：limit N


**非生产MySQL：**

1.支持读写操作（select/update/delete/insert/desc/show等语法）

2.默认limit 500，支持自定义limit N，当N大于1000时，重写为limit 1000

3.为保证数据安全，不支持limit N offset N语法，该语法会被强制重写为：limit N


**MongoDB&Redis：**

由于连接的都是slave，因此支持只读操作，同时请确保数据的安全
```

**部署**
---------
**step1**：拉取docker镜像

```bash
docker pull lazzyfu/sqlaudit
或者（下面加速）：
docker pull registry.docker-cn.com/lazzyfu/sqlaudit:latest
```

**step2**：启动容器
```bash
# 找出刚拉取的容器image id，假设为：0a2b9265372d
docker images

# 启动容器，8000端口不可变，80端口自定义即可
docker run -itd -p 80:8000 --name=sqlaudit 0a2b9265372d /bin/bash

# 获取容器的id，并进入容器，假设为：a8ca385bc290
docker ps -a
docker exec -it a8ca385bc290 /bin/bash
```

**step3**：配置域名
```bash
# 将域名修改为自己自定义的域名
vim /etc/nginx/conf.d/nginx.conf

# 更改server_name即可
server_name sqlaudit.example.com;
```

**step4**：配置用户认证
支持两种认证方式：

1. 后台管理员自行创建用户
此时需要管理员自行创建用户，分配给开发使用
```python
cd /data/web/AuditSQL/AuditSQL/
vim settings.py

# 注释掉'django_auth_ldap.backend.LDAPBackend'
# 其他ldap配置的都不需要修改

AUTHENTICATION_BACKENDS = [
    #'django_auth_ldap.backend.LDAPBackend',
    'django.contrib.auth.backends.ModelBackend',
]
```

2. 集成域或LDAP进行用户认证
```python
cd /data/web/AuditSQL/AuditSQL/
vim settings.py

# 修改为自己公司的ldap服务器地址
# 不注释'django_auth_ldap.backend.LDAPBackend'
AUTHENTICATION_BACKENDS = [
    'django_auth_ldap.backend.LDAPBackend',
    'django.contrib.auth.backends.ModelBackend',
]

AUTH_LDAP_SERVER_URI = "ldap://192.168.200.1"

# uid为用户名，需要单独绑定一个账号用于认证
AUTH_LDAP_BIND_DN = "uid=devops,cn=users,cn=accounts,dc=test,dc=com"
# uid对应用户的密码
AUTH_LDAP_BIND_PASSWORD = "devops123.com"
AUTH_LDAP_USER_SEARCH = LDAPSearch("cn=accounts,dc=test,dc=com", ldap.SCOPE_SUBTREE, "(uid=%(user)s)")

# 下面字段必须存在，管理字段可自定义
# username：用户名, email：邮箱地址, displayname：对应的昵称或中文名
# 按照自己公司的ldap字段进行修改映射
AUTH_LDAP_USER_ATTR_MAP = {"username": "username", 'email': 'mail', "displayname": 'givenName'}
```

**step5**：服务管理
```bash
# 启动mysql服务
chown -R mysql:mysql /var/lib/mysql
service mysql restart

# 启动redis
service redis restart

# 启动uwsgi服务
uwsgi --ini /etc/nginx/conf.d/AuditSQL_uwsgi.ini

# 启动asgi服务
cd /data/web/AuditSQL
nohup daphne -b 0.0.0.0 -p 8001 -v2 AuditSQL.asgi:application --access-log=/var/log/daphnei.log &

# 启动nginx
service nginx restart

# 启动celery
/etc/init.d/celeryd restart

# 启动inception
nohup /opt/inception/bin/Inception --defaults-file=/etc/inception.cnf &
```

记得更新下最新的代码，git pull哦

最后：
每次修改项目配置文件后，需重启如下服务，否则不生效
```bash
# 找出uwsgi的父id，然后kill掉，假设为：1322
ps -ef |grep uwsgi
kill -3 1322

# 然后在启动uwsgi
uwsgi --ini /etc/nginx/conf.d/AuditSQL_uwsgi.ini

# 重启nginx
service nginx restart
```

如何升级
---------
cd /data/web/AuditSQL

git pull

python manage.py migrate

python manage.py collectstatic

然后重启uwsgi, nginx, celeryd服务即可