## 部署
部署请参考：

https://github.com/lazzyfu/AuditSQL/blob/master/documents/install.md

## 系统默认账号
* 假设域名为：opsql.example.com
* 前台地址：http://opsql.example.com
* 后台地址：http://opsql.example.com/admin
* 系统自带的默认用户账号（密码在后台请自行更改即可）：
  - admin / 1234.com (后台管理账号)

## 修改配置

系统配置文件：

/data/web/opsql/config/config.py


该配置文件config.py存放了整个系统的初始化配置

包括redis、mysql、soar、ldap等等，因此不需要再修改settings.py文件

请务必按照自己的需求修改即可，修改完成后，请务必重启uwsgi服务


## 服务管理
```bash
# 启动redis服务
systemctl start redis.service  

# 启动supervisor服务
chown -R nginx. /data/web
supervisord -c /etc/supervisor/supervisord.conf 

# 查看配置的服务是否均已启动
# celery,daphne,uwsgi,celerybeat
supervisorctl status 

# 启动nginx服务
systemctl restart nginx.service
```

## 升级
```bash
# 拉取代码并更新
git pull
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic

# 重启服务
最后需要重启uwsgi、nginx、celery服务
```
