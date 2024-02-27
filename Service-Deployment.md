# 部署服务
> [!TIP]
> 下面使用Supervisor方式管理服务启动，您也可以使用其他方式，例如systemd等

## 使用Supervisor
> 系统版本Centos7.x

### 目录结构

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

### 创建www用户
```shell
useradd www -s /sbin/nologin
chown -R www. /usr/local/goinsight/
```

### 部署supervisor服务
#### 安装依赖包
```shell
yum -y install python36
pip3.6 install supervisor
echo_supervisord_conf > /etc/supervisord.conf
```

#### 取消配置文件注释
vim /etc/supervisord.conf
```config
[include]
files = supervisord.d/*.ini
```

#### 启动supervisord服务
```shell
/usr/local/bin/supervisord -c /etc/supervisord.conf
```

### 配置goinsight
#### 编辑配置文件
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
### 加载服务
```shell
supervisorctl update goInsight
```

#### 查看服务状态
```shell
[root@e77118f964cd goinsight]# supervisorctl status
goinsight                        RUNNING   pid 126, uptime 0:03:47
```