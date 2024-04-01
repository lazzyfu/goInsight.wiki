# 部署服务
> [!TIP]
> 下面使用Supervisor方式管理服务启动，系统版本Centos7.x

## 一、目录结构

请手动创建下面目录，并下载最新的goinsight二进制包到bin目录下。

```shell
[root@e77118f964cd goinsight]# tree /usr/local/goinsight
/usr/local/goinsight
|-- bin
|   `-- goinsight-linux-amd64
|-- config.yaml
`-- logs
    |-- 2024-02-04.log
    `-- goinsight.log
```

## 二、创建www用户
```shell
useradd www -s /sbin/nologin
chown -R www. /usr/local/goinsight/
```

## 三、部署supervisor服务
### 1.安装依赖包
```shell
yum -y install python36
pip3.6 install supervisor
echo_supervisord_conf > /etc/supervisord.conf
```

### 2.取消配置文件注释
vim /etc/supervisord.conf
```config
[include]
files = supervisord.d/*.ini
```

### 3.启动supervisord服务
```shell
/usr/local/bin/supervisord -c /etc/supervisord.conf
```

## 四、配置goinsight
### 1.编辑配置文件
vim /etc/supervisord.d/goinsight.ini
```shell
[program:goinsight]
user=www
autorestart=true
directory=/usr/local/goinsight
command=/usr/local/goinsight/bin/goinsight-linux-amd64 -config /usr/local/goinsight/config.yaml
redirect_stderr=true
stdout_logfile=/usr/local/goinsight/logs/goinsight.log
```
### 2.加载服务
```shell
supervisorctl update goInsight
```

### 3.查看服务状态
```shell
[root@e77118f964cd goinsight]# supervisorctl status
goinsight                        RUNNING   pid 126, uptime 0:03:47
```

## 五、安装gh-ost
> GitHub's Online Schema-migration Tool for MySQL

[gh-ost](https://github.com/github/gh-ost)提供在线改表能力，请直接下载RPM包安装即可。

安装完成后，记得修改`config.yaml`配置里面gh-ost的路径。


## 六、访问WEB
> 请确保防火墙放通了您启动服务时指定的port端口

现在您可以访问goInsight的Web地址：http://ip:port/

请输入系统默认的管理员账号密码，管理员默认未开启双因素身份认证，登录后请及时修改密码。

* 默认管理员账号：admin
* 默认管理员密码：1234.Com!

## 七、安全考虑

您在生产使用时，建议在服务前加一层Nginx+SSL转发，即https转发到http，避免直接暴露为http。

# 升级
升级很简单，您只需要下载最新的安装包，解压后替换掉二进制启动文件，然后重启服务即可。重启服务，如果新版本有表结构更新、数据初始化等操作，系统会自动更新。


