部署/升级
===============

### 部署（两种部署方式，任选一种即可）
#### 方式一：源码部署文档（不推荐）
_[手动部署 install.txt <点击查看>](https://github.com/lazzyfu/AuditSQL/blob/master/media/files/install.txt)_

#### 方式二：Docker部署（已封装成docker镜像，执行拉取，启动服务即可）
_首先需要安装docker服务，官网：https://www.docker.com/_

_docker加速地址：https://registry.docker-cn.com_
> docker pull registry.docker-cn.com/lazzyfu/auditsql

> 您也可以使用适用于 Mac 的 Docker 和适用于 Windows 的 Docker 来进行设置

step1：拉取docker镜像
```bash
docker pull registry.docker-cn.com/lazzyfu/auditsql
```

step2：启动docker容器
```bash
docker images
docker run -itd -p 80:8000 --name=auditsql 459ad0efb89d /bin/bash
```

step3：进入docker容器
```bash
docker exec -it 2d91d72dd15f /bin/bash
```

step4：修改域名

vim /etc/nginx/conf.d/nginx.conf
```bash
# 改成自己的域名
# 需要做域名解析或者自己本地hosts文件绑定宿主机IP
server_name auditsql.example.com;
```

step4：修改默认配置

vim /data/web/AuditSQL/AuditSQL/settings.py

修改下面部分
```python
#  如果不启用ldap登陆支持，必须注释下面
AUTHENTICATION_BACKENDS = [
    # 'django_auth_ldap.backend.LDAPBackend',
    'django.contrib.auth.backends.ModelBackend',
]

# 邮箱账号
## 修改成自己公司的邮箱账户
## 该账户用于实时发送审核邮件
## 不配置，则无法发送通知
EMAIL_HOST = 'smtp.163.com'
EMAIL_PORT = 25
EMAIL_HOST_USER = 'lazzyfu'
EMAIL_HOST_PASSWORD = '123.com'
EMAIL_USE_TLS = False
EMAIL_FROM = 'lazzyfu@163.com'

# LDAP配置
## 若不使用LDAP进行认证，注释上面的'django_auth_ldap.backend.LDAPBackend'
## ldap 服务器地址
AUTH_LDAP_SERVER_URI = "ldap://XXX.NET"
# AUTH_LDAP_START_TLS = True
AUTH_LDAP_ALWAYS_UPDATE_USER = True
## ldap绑定用户名，用户所在的绝对路径
AUTH_LDAP_BIND_DN = "CN=lazzyfu,OU=xx,DC=xx,DC=xx"
## ldap绑定用户名的密码
AUTH_LDAP_BIND_PASSWORD = "123.com"
## 搜索
AUTH_LDAP_USER_SEARCH = LDAPSearch("OU=xx科技,OU=xxx集团,DC=XXX,DC=NET", ldap.SCOPE_SUBTREE, "(CN=%(user)s)")

# 下面字段必须存在
## username：用户名
## email：邮箱地址
## displayname：对应的昵称或中文名
## key：为数据库字段
## value：为ldap对应字段
AUTH_LDAP_USER_ATTR_MAP = {"username": "cn", 'email': 'mail', "displayname": 'displayName'}

# 若需要调试ldap，不注释下面代码
# logger = logging.getLogger('django_auth_ldap')
# logger.addHandler(logging.StreamHandler())
# logger.setLevel(logging.DEBUG)
```

step5：开启服务(请务必确保下面服务启动)

#启动mysql
```bash
chown -R mysql:mysql /var/lib/mysql
service mysql start
```

#启动redis
```bash
service redis start
```

#启动uwsgi服务
```bash
uwsgi --ini /etc/nginx/conf.d/AuditSQL_uwsgi.ini
```

#启动asgi服务
```bash
cd /data/web/AuditSQL
nohup daphne -b 0.0.0.0 -p 8001 -v2 AuditSQL.asgi:application --access-log=/var/log/daphnei.log &
```

#启动nginx服务
```bash
service nginx start
```

#启动celery服务
```bash
/etc/init.d/celeryd start
```

#启动inception服务
```bash
nohup /opt/inception/bin/Inception --defaults-file=/etc/inception.cnf &
```

step6：访问

如果没有域名解析，请在本机hosts文件中绑定域名，例如：宿主机IP为：10.72.63.127

```bash
10.72.63.127 auditsql.example.com
```

最后，浏览器访问：auditsql.example.com即可

由于暂时没时间，忘了更新权限表，请将auditsql.auditsql_permission 表的权限更新为：

```
can_mysql_user
can_scheduled
can_commit
can_export
can_execute
can_approve 
```

多余的删除即可


## 升级
```bash
cd /data/web/AuditSQL

# 如果存在冲突文件，请删除本地冲突文件
# 拉取更新的代码
git pull

# 安装可能需要的更新依赖包
pip3.6 install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple

# 创建表结构
python manage.py migrate

# 拷贝静态文件
python manage.py collectstatic

# 最后重启相关服务
```
