## 升级（修复bug、优化、增加新功能）

```bash
cd /data/web/sqlaudit

# 拉取最新的master代码
git pull

# 同步新的pip包（有可能有新的安装依赖包）
pip install -r requirements.txt

# 同步新的表结构（有可能有新的表结构）
python manage.py migrate

# 同步新的html文件（有可能有新的html文件）
python manage.py collectstatic

# 重启uwsgi和celery服务
supervisorctl restart uwsgi
/etc/init.d/celeryd restart
```