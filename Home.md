# 部署

为了便于大家的使用，减去安装部署，调试的工作量，我已经将其打包成了一个docker容器(可以理解成docker虚拟机)。

## 后台地址以及账号密码
* 默认域名为：http://sqlaudit.example.com
* 前台地址：http://sqlaudit.example.com
* 后台地址：http://sqlaudit.example.com/admin
* 后台默认账户和密码：admin / 1234.com
* docker内mysql账号：root / 123.com
* 访问方式：mysql -uroot -p123.com -h127.0.0.1


## 步骤
#### 1.拉取docker镜像
```bash
方法一： 直接拉取
docker pull lazzyfu/sqlaudit

方法二： 国内源加速拉取
docker pull registry.docker-cn.com/lazzyfu/sqlaudit:latest
```

#### 2.启动docker容器
启动容器：

执行`docker images`找出刚拉取的容器`image id`，假设为：0a2b9265372d

```bash
# 80端口为外部端口，可自行更改
# 8000为docker内部服务端口，8000端口不可改变
docker run -itd -p 80:8000 --name=sqlaudit 0a2b9265372d /bin/bash
```

进入容器：

执行`docker ps -a`获取刚启动容器的id，假设为：a8ca385bc290

```bash
docker exec -it a8ca385bc290 /bin/bash
```

#### 3.配置域名
将域名修改为自己自定义的域名

```bash
vim /etc/nginx/conf.d/nginx.conf

# 将server_name修改成自己的域名
server_name sqlaudit.example.com;
```

#### 4.启动服务
```bash
# 启动mysql服务
chown -R mysql:mysql /var/lib/mysql
service mysql restart

# 启动redis
service redis restart

# 启动supervisor服务
# 重启uwsgi服务
# supervisorctl restart uwsgi 
supervisord -c /etc/supervisord.conf

# 查看uwsgi/daphne/inception服务状态
supervisorctl status

# 启动nginx
service nginx start

# 启动celery
/etc/init.d/celeryd start

# 启动本地sshd服务
# 如果需要使用Xterm功能
service sshd start
```
#### 5.测试
访问前台：`http://sqlaudit.example.com`，输入：用户名：`admin`，密码：`1234.com` 看是否可以登录

访问后台：`http://sqlaudit.example.com/admin`，输入：用户名：`admin`，密码：`1234.com` 看是否可以登录

#### 6.更新最新代码
```bash
# 拉取代码并更新
cd /data/web/sqlaudit
git pull
pip install -r requirements.txt
python manage.py makemigrations --merge
python manage.py migrate
python manage.py collectstatic

# 重启服务
supervisorctl restart uwsgi 
/etc/init.d/celery retart
service nginx restart
```

## 升级（修复bug、优化、增加新功能）

```bash
cd /data/web/sqlaudit

# 拉取最新的master代码
git pull

# 同步新的pip包（有可能有新的安装依赖包）
pip install -r requirements.txt

# 同步新的表结构（有可能有新的表结构）
python manage.py makemigrations --merge
python manage.py migrate

# 同步新的html文件（有可能有新的html文件）
python manage.py collectstatic
```
