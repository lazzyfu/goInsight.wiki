* [安装Django项目依赖包](#安装django项目依赖包)
* [安装UWSGI和GUNICORN服务](#安装uwsgi和gunicorn服务)
* [收集Django静态文件](#收集django静态文件)
* [部署Redis服务](#部署redis服务)
* [配置数据库连接](#配置数据库连接)
* [关闭DEBUG](#关闭DEBUG)
* [初始化库表结构](#初始化库表结构)
* [初始化数据](#初始化数据)
* [部署supervisor服务](#部署supervisor服务)
* [配置supervisor服务](#配置supervisor服务)
* [启动服务](#启动服务)

### 安装Django项目依赖包
```bash
cd /data/www/yasql/yasql
/venvyasql/bin/pip3.7 install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple
```
>最好选择一个干净的系统，最好本地不要有自己安装的mysql包，否则在安装mysql-client时报ln类的错误。当然您也可以ln解决

### 安装UWSGI和GUNICORN服务
```bash
/venvyasql/bin/pip3.7 install gunicorn -i https://mirrors.aliyun.com/pypi/simple
/venvyasql/bin/pip3.7 install uwsgi -i https://mirrors.aliyun.com/pypi/simple
```

### 收集Django静态文件
```bash
cd /data/www/yasql/yasql
mkdir static
/venvyasql/bin/python3.7 manage.py collectstatic
```

### 部署Redis服务
>你也可以使用远程redis，本地不需要部署，我为了省事，就部署在本地了

```bash
yum -y install redis

# 更改redis配置
vim /etc/redis.conf
----------------------------
# 配置改为如下，此处设置密码
bind 127.0.0.1
requirepass 1234.com
----------------------------

# 启动redis服务
systemctl enable redis.service
systemctl start redis.service
```

### 配置数据库连接
vim /data/www/yasql/yasql/config.py

> 请按照config.py文件里面的提示配置MySQL和Redis的地址和账号

### 关闭DEBUG
vim /data/www/yasql/yasql/config.py

```python
# 关闭debug，本地开发时打开
# 生产环境请务必改为：DEBUG_ENABLED = False
DEBUG_ENABLED = False
```

### 初始化库表结构
> 您已配置好了MySQL和Redis的地址和账号，并能够访问

执行migrate生成表结构，该操作会连接到上面的MySQL数据库创建表结构

>如果报数据库无法连接，请检查config.py里面的MySQL配置是否正确

`/venvyasql/bin/python3.7 manage.py migrate`

### 初始化数据
`/venvyasql/bin/python3.7 manage.py loaddata initial_data.json`

### 部署supervisor服务
```bash
/usr/local/bin/pip3.7 install supervisor
/usr/local/bin/echo_supervisord_conf > /etc/supervisord.conf
```

```editorconfig
vim /etc/supervisord.conf
------------------------------
# 更改为
[include]
files = supervisord.d/*.conf
------------------------------
```

```bash
mkdir /etc/supervisord.d
cd  /etc/supervisord.d
```


### 配置supervisor服务
vim /etc/supervisord.d/yasql.conf
```editorconfig
[program:yasql-server]
user=www
autorestart=true
environment=DJANGO_SETTINGS_MODULE="yasql.settings"
directory=/data/www/yasql/yasql
command=/venvyasql/bin/python3 /venvyasql/bin/gunicorn -w 8 -b 127.0.0.1:8000 yasql.wsgi:application
redirect_stderr=true
stdout_logfile=/data/www/yasql/yasql/logs/yasql-server.log

[program:yasql-daphne]
user=www
autorestart=true
environment=DJANGO_SETTINGS_MODULE="yasql.settings"
directory=/data/www/yasql/yasql
numprocs=1
command=/venvyasql/bin/daphne -b 127.0.0.1 -p 8001 --proxy-headers -v2 yasql.asgi:application
redirect_stderr=true
stdout_logfile=/data/www/yasql/yasql/logs/yasql-daphne.log

[program:yasql-celery-dbtask]
user=www
environment=DJANGO_SETTINGS_MODULE="yasql.settings"
directory=/data/www/yasql/yasql
command=/venvyasql/bin/celery worker -A yasql -n localhost -Q dbtask -l info --time-limit=86400 --concurrency=20
redirect_stderr=true
stdout_logfile=/data/www/yasql/yasql/logs/yasql-celery-dbtask.log
numprocs=1
autostart=true
autorestart=true
startsecs=10
stopwaitsecs = 600
stopasgroup=true
priority=1000
```

### 启动supervisor服务
```bash
cd /data/www/yasql/yasql
 
# 创建日志目录
mkdir /data/www/yasql/yasql/{logs,static}

# 启动supervisor进程
/usr/local/bin/supervisord -c /etc/supervisord.conf
```

### 查看服务状态
```bash
[root@localhost ~]# supervisorctl status
yasql-celery-dbtask              RUNNING   pid 4986, uptime 0:00:11
yasql-daphne                     RUNNING   pid 4984, uptime 0:00:11
yasql-server                     RUNNING   pid 4985, uptime 0:00:11
```

### 日志位置
/data/www/yasql/yasql/logs