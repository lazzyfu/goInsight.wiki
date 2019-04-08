# 部署

部署请参考：

https://github.com/lazzyfu/AuditSQL/blob/master/documents/install.txt

## 系统默认账号
* 前台地址：http://sqlaudit.example.com
* 后台地址：http://sqlaudit.example.com/admin
* 系统自带的默认用户账号（密码在后台请自行更改即可）：
  - admin / 1234.com (后台管理账号)
  - zhangsan / 1234.com
  - lisi / 1234.com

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
