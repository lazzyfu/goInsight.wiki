安装部署
===============

_tips：_

_下面的nginx中的域名务必改成自己的，谢谢_

#系统版本要求

CentOS release 6.9（Inception可能无法在centos7上编译通过，建议选择centos6.x）

配置：2核4G内存

#安装依赖包
```bash
yum -y install net-tools vim lsof lrzsz bzip2-devel gcc gcc-c++ make automake unzip curl curl-devel perl perl-devel expat expat-devel zlib zlib-devel asciidoc xmlto gettext-devel openssh-clients openssl-devel openssl mlocate python-devel openldap-devel
```

#安装python
```bash
cd /usr/local/src
wget https://www.python.org/ftp/python/3.6.4/Python-3.6.4.tgz
tar -zxf Python-3.6.4.tgz
./configure --prefix=/usr && make && make altinstall
```

#安装虚拟环境
```bash
pip3.6 install virtualenv -i https://mirrors.aliyun.com/pypi/simple
```

#创建项目所需的虚拟环境venv_py36
```bash
cd /root
virtualenv venv_py36 --python=`which python3.6`
```

#修改.bashrc,系统用户登录自动激活虚拟环境。
#在vim /root/.bashrc下增加以下命令
```bash
source ~/venv_py36/bin/activate
```

#安装Git
```bash
cd /usr/local/src
wget https://github.com/git/git/archive/master.zip
unzip master.zip
make prefix=/usr all
make prefix=/usr install
```

#在.bashrc下增加以下命令
```bash
export PATH=$PATH:/usr/libexec/git-core
```

#安装mysql
```bash
yum -y install http://www.percona.com/downloads/percona-release/redhat/0.1-4/percona-release-0.1-4.noarch.rpm
yum -y install Percona-Server-server-56  Percona-Server-devel-56

设置mysql的root密码为：123.com，也可设置为其他，但是下面的settings.py文件记得要改过来
```

#初始化django环境
#拉取django项目代码
#拉取后，将settings_bak.py修改为settings.py
#创建web目录
```bash
mkdir /data/web -p
cd /data/web && git clone https://github.com/lazzyfu/AuditSQL.git
chown -R nginx. /data/web
```

#安装依赖的django项目开发包
```bash
pip3.6 install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple
```


#安装redis
```bash
yum -y install redis
```

#安装nginx
```bash
rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm
yum -y install nginx
```

#配置nginx
```text
vim /etc/nginx/conf.d/nginx.conf

server {
    listen      8000;
    server_name sqlaudit.example.com;
    charset     utf-8;

    #max upload size
    client_max_body_size 75M;

    #django media directory
    location /media  {
        alias /data/web/AuditSQL/media;
    }

    #django static directory
    location /static {
        alias /data/web/AuditSQL/static;
    }

    #uwsgi 反向代理
    location / {
        uwsgi_pass  unix://///data/web/AuditSQL_uwsgi.sock;

        #the uwsgi_params file you installed
        include     /etc/nginx/uwsgi_params;
    }

    #daphne 反向代理
    location /ws {
      proxy_pass http://0.0.0.0:8001;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_redirect     off;
      proxy_set_header   Host $host;
      proxy_set_header   X-Real-IP $remote_addr;
      proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header   X-Forwarded-Host $server_name;
      proxy_read_timeout  36000s;
      proxy_send_timeout  36000s;
    }
      location /ssh {
          proxy_pass http://0.0.0.0:8001;
          proxy_http_version 1.1;
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection "upgrade";
          proxy_redirect     off;
          proxy_set_header   Host $host;
          proxy_set_header   X-Real-IP $remote_addr;
          proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header   X-Forwarded-Host $server_name;
          proxy_read_timeout  36000s;
    }
}
```

#安装uwsgi
```bash
pip install uwsgi
```

#配置uwsgi
```text
vim /etc/nginx/conf.d/AuditSQL_uwsgi.ini

[uwsgi]
#nginx用户的uid
uid = nginx
chdir = /data/web/AuditSQL
module = AuditSQL.wsgi
home = /root/venv_py36
socket = /data/web/AuditSQL_uwsgi.sock
master = true
processes = 4
threads = 2
max-requests = 6000
chmod-socket = 664
vacuum = true
daemonize = /var/log/uwsgi.log
```

#配置数据库(字符集utf8，否则执行python manage.py migrate会报编码错误)
```bash
create database auditsql character set utf8
```

#配置django的settings.py文件
```text
cp settings_bak.py settings.py

# 数据库连接
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'auditsql',
        'USER': 'root',
        'HOST': 'localhost',
        'PASSWORD': '123.com',
        'OPTIONS': {
            'init_command': "SET sql_mode='STRICT_TRANS_TABLES'",
            'charset': 'utf8mb4'
        }
    }
}

# ldap配置
# 根据公司的ldap进行配置
AUTH_LDAP_SERVER_URI = "ldap://192.168.200.1"
# AUTH_LDAP_START_TLS = True
AUTH_LDAP_ALWAYS_UPDATE_USER = True

AUTH_LDAP_BIND_DN = "uid=devops,cn=users,cn=accounts,dc=test,dc=com"
AUTH_LDAP_BIND_PASSWORD = "devops123.com"
AUTH_LDAP_USER_SEARCH = LDAPSearch("cn=accounts,dc=test,dc=com", ldap.SCOPE_SUBTREE, "(uid=%(user)s)")

# 下面字段必须存在，管理字段可自定义
# username：用户名
# email：邮箱地址
# displayname：对应的昵称或中文名
# 按照自己公司的ldap字段进行修改映射
AUTH_LDAP_USER_ATTR_MAP = {"username": "username", 'email': 'mail', "displayname": 'givenName'}

# 若需要调试ldap，不注释下面代码
# logger = logging.getLogger('django_auth_ldap')
# logger.addHandler(logging.StreamHandler())
# logger.setLevel(logging.DEBUG)

# Inception配置
# 直接使用本地的mysql作为备份主机
INCEPTION_HOST = '127.0.0.1'
INCEPTION_PORT = 6033
INCEPTION_BACKUP_HOST = '127.0.0.1'
INCEPTION_BACKUP_USER = 'root'
INCEPTION_BACKUP_PASSWORD = '123.com'
INCEPTION_BACKUP_PORT = 3306


# webshell主机，使用本机地址即可
WEBSHELL_HOST = '127.0.0.1'
WEBSHELL_PORT = 22
WEBSHELL_USER = 'webshell'
WEBSHELL_PASSWORD = 'webshell123.com'

# 远程mysql的用户名和密码
# 用来连接远程mysql库
# 所有mysql实例必须建立该用户和授权，用户名和密码自定义即可
REMOTE_MYSQL_USER = 'incep_user'
REMOTE_MYSQL_PASSWORD = 'Incep@123.com'

```


#初始化数据表
```bash
cd /data/web/AuditSQL
python manage.py migrate
```

#处理静态文件
```bash
python manage.py collectstatic
```

#启动uwsgi
```bash
uwsgi --ini /etc/nginx/conf.d/AuditSQL_uwsgi.ini
```

#启动daphne服务（服务websocket）
```bash
cd /data/web/AuditSQL
nohup daphne -b 0.0.0.0 -p 8001 -v2 AuditSQL.asgi:application --access-log=/var/log/daphnei.log &
```

#启动nginx
```bash
service nginx start
```

#启动redis
#redis默认配置即可
```bash
service redis start
```


#配置celery启动脚本
#同级目录下有celeryd文件
```bash
vim /etc/init.d/celeryd
chmod +x /etc/init.d/celeryd

#!/bin/sh -e
# ============================================
#  celeryd - Starts the Celery worker daemon.
# ============================================
#
# :Usage: /etc/init.d/celeryd {start|stop|force-reload|restart|try-restart|status}
# :Configuration file: /etc/default/celeryd (or /usr/local/etc/celeryd on BSD)
#
# See http://docs.celeryproject.org/en/latest/userguide/daemonizing.html#generic-init-scripts


### BEGIN INIT INFO
# Provides:          celeryd
# Required-Start:    $network $local_fs $remote_fs
# Required-Stop:     $network $local_fs $remote_fs
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: celery task worker daemon
### END INIT INFO
#
#
# To implement separate init-scripts, copy this script and give it a different
# name.  That is, if your new application named "little-worker" needs an init,
# you should use:
#
#   cp /etc/init.d/celeryd /etc/init.d/little-worker
#
# You can then configure this by manipulating /etc/default/little-worker.
#
VERSION=10.1
echo "celery init v${VERSION}."
if [ $(id -u) -ne 0 ]; then
    echo "Error: This program can only be used by the root user."
    echo "       Unprivileged users must use the 'celery multi' utility, "
    echo "       or 'celery worker --detach'."
    exit 1
fi

origin_is_runlevel_dir () {
    set +e
    dirname $0 | grep -q "/etc/rc.\.d"
    echo $?
}

# Can be a runlevel symlink (e.g., S02celeryd)
if [ $(origin_is_runlevel_dir) -eq 0 ]; then
    SCRIPT_FILE=$(readlink "$0")
else
    SCRIPT_FILE="$0"
fi
SCRIPT_NAME="$(basename "$SCRIPT_FILE")"

DEFAULT_USER="celery"
DEFAULT_PID_FILE="/var/run/celery/%n.pid"
DEFAULT_LOG_FILE="/var/log/celery/%n%I.log"
DEFAULT_LOG_LEVEL="INFO"
DEFAULT_NODES="celery"
DEFAULT_CELERYD="-m celery worker --detach"

if [ -d "/etc/default" ]; then
    CELERY_CONFIG_DIR="/etc/default"
else
    CELERY_CONFIG_DIR="/usr/local/etc"
fi

CELERY_DEFAULTS=${CELERY_DEFAULTS:-"$CELERY_CONFIG_DIR/${SCRIPT_NAME}"}

# Make sure executable configuration script is owned by root
_config_sanity() {
    local path="$1"
    local owner=$(ls -ld "$path" | awk '{print $3}')
    local iwgrp=$(ls -ld "$path" | cut -b 6)
    local iwoth=$(ls -ld "$path" | cut -b 9)

    if [ "$(id -u $owner)" != "0" ]; then
        echo "Error: Config script '$path' must be owned by root!"
        echo
        echo "Resolution:"
        echo "Review the file carefully, and make sure it hasn't been "
        echo "modified with mailicious intent.  When sure the "
        echo "script is safe to execute with superuser privileges "
        echo "you can change ownership of the script:"
        echo "    $ sudo chown root '$path'"
        exit 1
    fi

    if [ "$iwoth" != "-" ]; then  # S_IWOTH
        echo "Error: Config script '$path' cannot be writable by others!"
        echo
        echo "Resolution:"
        echo "Review the file carefully, and make sure it hasn't been "
        echo "modified with malicious intent.  When sure the "
        echo "script is safe to execute with superuser privileges "
        echo "you can change the scripts permissions:"
        echo "    $ sudo chmod 640 '$path'"
        exit 1
    fi
    if [ "$iwgrp" != "-" ]; then  # S_IWGRP
        echo "Error: Config script '$path' cannot be writable by group!"
        echo
        echo "Resolution:"
        echo "Review the file carefully, and make sure it hasn't been "
        echo "modified with malicious intent.  When sure the "
        echo "script is safe to execute with superuser privileges "
        echo "you can change the scripts permissions:"
        echo "    $ sudo chmod 640 '$path'"
        exit 1
    fi
}

if [ -f "$CELERY_DEFAULTS" ]; then
    _config_sanity "$CELERY_DEFAULTS"
    echo "Using config script: $CELERY_DEFAULTS"
    . "$CELERY_DEFAULTS"
fi

# Sets --app argument for CELERY_BIN
CELERY_APP_ARG=""
if [ ! -z "$CELERY_APP" ]; then
    CELERY_APP_ARG="--app=$CELERY_APP"
fi

# Options to su
# can be used to enable login shell (CELERYD_SU_ARGS="-l"),
# or even to use start-stop-daemon instead of su.
CELERYD_SU=${CELERY_SU:-"su"}
CELERYD_SU_ARGS=${CELERYD_SU_ARGS:-""}

CELERYD_USER=${CELERYD_USER:-$DEFAULT_USER}

# Set CELERY_CREATE_DIRS to always create log/pid dirs.
CELERY_CREATE_DIRS=${CELERY_CREATE_DIRS:-0}
CELERY_CREATE_RUNDIR=$CELERY_CREATE_DIRS
CELERY_CREATE_LOGDIR=$CELERY_CREATE_DIRS
if [ -z "$CELERYD_PID_FILE" ]; then
    CELERYD_PID_FILE="$DEFAULT_PID_FILE"
    CELERY_CREATE_RUNDIR=1
fi
if [ -z "$CELERYD_LOG_FILE" ]; then
    CELERYD_LOG_FILE="$DEFAULT_LOG_FILE"
    CELERY_CREATE_LOGDIR=1
fi

CELERYD_LOG_LEVEL=${CELERYD_LOG_LEVEL:-${CELERYD_LOGLEVEL:-$DEFAULT_LOG_LEVEL}}
CELERY_BIN=${CELERY_BIN:-"celery"}
CELERYD_MULTI=${CELERYD_MULTI:-"$CELERY_BIN multi"}
CELERYD_NODES=${CELERYD_NODES:-$DEFAULT_NODES}

export CELERY_LOADER

if [ -n "$2" ]; then
    CELERYD_OPTS="$CELERYD_OPTS $2"
fi

CELERYD_LOG_DIR=`dirname $CELERYD_LOG_FILE`
CELERYD_PID_DIR=`dirname $CELERYD_PID_FILE`

# Extra start-stop-daemon options, like user/group.
if [ -n "$CELERYD_CHDIR" ]; then
    DAEMON_OPTS="$DAEMON_OPTS --workdir=$CELERYD_CHDIR"
fi


check_dev_null() {
    if [ ! -c /dev/null ]; then
        echo "/dev/null is not a character device!"
        exit 75  # EX_TEMPFAIL
    fi
}


maybe_die() {
    if [ $? -ne 0 ]; then
        echo "Exiting: $* (errno $?)"
        exit 77  # EX_NOPERM
    fi
}

create_default_dir() {
    if [ ! -d "$1" ]; then
        echo "- Creating default directory: '$1'"
        mkdir -p "$1"
        maybe_die "Couldn't create directory $1"
        echo "- Changing permissions of '$1' to 02755"
        chmod 02755 "$1"
        maybe_die "Couldn't change permissions for $1"
        if [ -n "$CELERYD_USER" ]; then
            echo "- Changing owner of '$1' to '$CELERYD_USER'"
            chown "$CELERYD_USER" "$1"
            maybe_die "Couldn't change owner of $1"
        fi
        if [ -n "$CELERYD_GROUP" ]; then
            echo "- Changing group of '$1' to '$CELERYD_GROUP'"
            chgrp "$CELERYD_GROUP" "$1"
            maybe_die "Couldn't change group of $1"
        fi
    fi
}


check_paths() {
    if [ $CELERY_CREATE_LOGDIR -eq 1 ]; then
        create_default_dir "$CELERYD_LOG_DIR"
    fi
    if [ $CELERY_CREATE_RUNDIR -eq 1 ]; then
        create_default_dir "$CELERYD_PID_DIR"
    fi
}

create_paths() {
    create_default_dir "$CELERYD_LOG_DIR"
    create_default_dir "$CELERYD_PID_DIR"
}

export PATH="${PATH:+$PATH:}/usr/sbin:/sbin"


_get_pidfiles () {
    # note: multi < 3.1.14 output to stderr, not stdout, hence the redirect.
    ${CELERYD_MULTI} expand "${CELERYD_PID_FILE}" ${CELERYD_NODES} 2>&1
}


_get_pids() {
    found_pids=0
    my_exitcode=0

    for pidfile in $(_get_pidfiles); do
        local pid=`cat "$pidfile"`
        local cleaned_pid=`echo "$pid" | sed -e 's/[^0-9]//g'`
        if [ -z "$pid" ] || [ "$cleaned_pid" != "$pid" ]; then
            echo "bad pid file ($pidfile)"
            one_failed=true
            my_exitcode=1
        else
            found_pids=1
            echo "$pid"
        fi

    if [ $found_pids -eq 0 ]; then
        echo "${SCRIPT_NAME}: All nodes down"
        exit $my_exitcode
    fi
    done
}


_chuid () {
    ${CELERYD_SU} ${CELERYD_SU_ARGS} "$CELERYD_USER" -c "$CELERYD_MULTI $*"
}


start_workers () {
    if [ ! -z "$CELERYD_ULIMIT" ]; then
        ulimit $CELERYD_ULIMIT
    fi
    _chuid $* start $CELERYD_NODES $DAEMON_OPTS     \
                 --pidfile="$CELERYD_PID_FILE"      \
                 --logfile="$CELERYD_LOG_FILE"      \
                 --loglevel="$CELERYD_LOG_LEVEL"    \
                 $CELERY_APP_ARG                    \
                 $CELERYD_OPTS
}


dryrun () {
    (C_FAKEFORK=1 start_workers --verbose)
}


stop_workers () {
    _chuid stopwait $CELERYD_NODES --pidfile="$CELERYD_PID_FILE"
}


restart_workers () {
    _chuid restart $CELERYD_NODES $DAEMON_OPTS      \
                   --pidfile="$CELERYD_PID_FILE"    \
                   --logfile="$CELERYD_LOG_FILE"    \
                   --loglevel="$CELERYD_LOG_LEVEL"  \
                   $CELERY_APP_ARG                  \
                   $CELERYD_OPTS
}


kill_workers() {
    _chuid kill $CELERYD_NODES --pidfile="$CELERYD_PID_FILE"
}


restart_workers_graceful () {
    echo "WARNING: Use with caution in production"
    echo "The workers will attempt to restart, but they may not be able to."
    local worker_pids=
    worker_pids=`_get_pids`
    [ "$one_failed" ] && exit 1

    for worker_pid in $worker_pids; do
        local failed=
        kill -HUP $worker_pid 2> /dev/null || failed=true
        if [ "$failed" ]; then
            echo "${SCRIPT_NAME} worker (pid $worker_pid) could not be restarted"
            one_failed=true
        else
            echo "${SCRIPT_NAME} worker (pid $worker_pid) received SIGHUP"
        fi
    done

    [ "$one_failed" ] && exit 1 || exit 0
}


check_status () {
    my_exitcode=0
    found_pids=0

    local one_failed=
    for pidfile in $(_get_pidfiles); do
        if [ ! -r $pidfile ]; then
            echo "${SCRIPT_NAME} down: no pidfiles found"
            one_failed=true
            break
        fi

        local node=`basename "$pidfile" .pid`
        local pid=`cat "$pidfile"`
        local cleaned_pid=`echo "$pid" | sed -e 's/[^0-9]//g'`
        if [ -z "$pid" ] || [ "$cleaned_pid" != "$pid" ]; then
            echo "bad pid file ($pidfile)"
            one_failed=true
        else
            local failed=
            kill -0 $pid 2> /dev/null || failed=true
            if [ "$failed" ]; then
                echo "${SCRIPT_NAME} (node $node) (pid $pid) is down, but pidfile exists!"
                one_failed=true
            else
                echo "${SCRIPT_NAME} (node $node) (pid $pid) is up..."
            fi
        fi
    done

    [ "$one_failed" ] && exit 1 || exit 0
}


case "$1" in
    start)
        check_dev_null
        check_paths
        start_workers
    ;;

    stop)
        check_dev_null
        check_paths
        stop_workers
    ;;

    reload|force-reload)
        echo "Use restart"
    ;;

    status)
        check_status
    ;;

    restart)
        check_dev_null
        check_paths
        restart_workers
    ;;

    graceful)
        check_dev_null
        restart_workers_graceful
    ;;

    kill)
        check_dev_null
        kill_workers
    ;;

    dryrun)
        check_dev_null
        dryrun
    ;;

    try-restart)
        check_dev_null
        check_paths
        restart_workers
    ;;

    create-paths)
        check_dev_null
        create_paths
    ;;

    check-paths)
        check_dev_null
        check_paths
    ;;

    *)
        echo "Usage: /etc/init.d/${SCRIPT_NAME} {start|stop|restart|graceful|kill|dryrun|create-paths}"
        exit 64  # EX_USAGE
    ;;
esac

exit 0
```

#编辑celery配置文件
```text
vim /etc/default/celeryd

#Names of nodes to start
#  most people will only start one node:
CELERYD_NODES="worker1"
#  but you can also start multiple and configure settings
#  for each in CELERYD_OPTS
#CELERYD_NODES="worker1 worker2 worker3"
#  alternatively, you can specify the number of nodes to start:
#CELERYD_NODES=10

#Absolute or relative path to the 'celery' command:
CELERY_BIN="/root/venv/bin/celery"
#CELERY_BIN="/virtualenvs/def/bin/celery"

#App instance to use
#comment out this line if you don't use an app
CELERY_APP="AuditSQL"
#or fully qualified:
#CELERY_APP="proj.tasks:app"

#Where to chdir at start.
CELERYD_CHDIR="/data/web/AuditSQL/AuditSQL/"

#Extra command-line arguments to the worker
CELERYD_OPTS="--time-limit=7200 --concurrency=8 -B"
#Configure node-specific settings by appending node name to arguments:
#CELERYD_OPTS="--time-limit=300 -c 8 -c:worker2 4 -c:worker3 2 -Ofair:worker1"

#Set logging level to DEBUG
#CELERYD_LOG_LEVEL="DEBUG"

#%n will be replaced with the first part of the nodename.
CELERYD_LOG_FILE="/var/log/celery/%n%I.log"
CELERYD_PID_FILE="/var/run/celery/%n.pid"

#Workers should run as an unprivileged user.
#  You need to create this user manually (or you can choose
#  a user/group combination that already exists (e.g., nobody).
CELERYD_USER="root"
CELERYD_GROUP="root"

#If enabled pid and log directories will be created if missing,
#and owned by the userid/group configured.
CELERY_CREATE_DIRS=1
```

#启动celery
```bash
/etc/init.d/celeryd start
```


#安装Inception
#安装到/opt/inception目录下
#自己去github上搜索Inception下载，安装即可
```text
unzip inception-master.zip
cd inception-master
vim inception_build.sh
#修改为：
-DCMAKE_INSTALL_PREFIX=/opt/inception

./inception_build.sh debug
```

#配置inception
```text
vim /etc/inception.cnf

[inception]
general_log=1
general_log_file=/opt/inception/inception.log
port=6033
socket=/opt/inception/incption.socket
character-set-client-handshake=0
character-set-server=utf8
inception_remote_system_password=123.com
inception_remote_system_user=root
inception_remote_backup_port=3306
inception_remote_backup_host=127.0.0.1
inception_support_charset=utf8,utf8mb4
inception_enable_nullable=0
inception_check_primary_key=1
inception_check_column_comment=1
inception_check_table_comment=1
inception_osc_min_table_size=1
inception_ddl_support=1
inception_enable_blob_type=1
inception_check_column_default_value=1
inception_enable_identifer_keyword=1
inception_osc_check_replication_filters=0
inception_osc_recursion_method=none
inception_osc_bin_dir=/usr/bin/pt-online-schema-change
inception_check_timestamp_default=OFF
inception_enable_nullable=ON
inception_merge_alter_table=OFF
inception_max_update_rows=10000000
```

#启动inception
```text
nohup /opt/inception/bin/Inception --defaults-file=/etc/inception.cnf &
```

#汇总启动命令
```text
chown -R mysql:mysql /var/lib/mysql
service mysql restart
service redis restart
uwsgi --ini /etc/nginx/conf.d/AuditSQL_uwsgi.ini
cd /data/web/AuditSQL
nohup daphne -b 0.0.0.0 -p 8001 -v2 AuditSQL.asgi:application --access-log=/var/log/daphnei.log &
chown -R nginx. /data/web/
service nginx restart
/etc/init.d/celeryd restart
```

最后在在crontab里面添加如下：
```text
crontab -e

#杀掉inception并启动，清除僵尸进程
40 23 */1 * * ps -ef |grep inception |awk '{print $2}' |head -2|xargs kill -9
41 23 */1 * * nohup /opt/inception/bin/Inception --defaults-file=/etc/inception.cnf &
```

部署完成，最后需要修改pymysql文件，解决如下问题：

问题1：Pymysql在链接inception在判断版本时出现value error

解决办法：

修改Pymysql文件夹内的connections.py

修改为如下：
```text
self.server_version = '5.7.18-16-log'
if int(self.server_version.split('.', 1)[0]) >= 5:
   self.client_flag |= CLIENT.MULTI_RESULTS
```

问题2：Inception始终反馈"Must start as begin statement"的语法错误

解决办法：

修改Pymysql文件夹内的cursors.py

修改为如下：
```txt
if not self._defer_warnings:
    #self._show_warnings()
    pass
```
