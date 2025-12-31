# 目录
- [获取配置文件](#获取配置文件)
- [配置参数](#配置参数)
- [启动服务](#启动服务)
- [应用库表存储位置](#应用库表存储位置)


# 内容
GoInsight服务启动时需要指定一个配置文件，该配置文件包含了必要的数据库、账号等配置信息。

## 获取配置文件
解压安装包后，会看到一个`config.yaml.template`模版配置文件，将模版文件重命名为：

```bash
cp config.yaml.template config.yaml
```

## 配置参数

下面是配置文件参数的说明，请按照注释进行适当配置：

```yaml
# 应用配置
app:
    listen_address: "localhost:8083" # 应用监听地址
    environment: "dev" # 环境设置，可选值为dev/prod，生产写prod
    secret_key: "A9$k!pZ3@rT7&xQ1#Lf8^Vm2*Ws6%Hd0" # 必须32位长度，用于登录认证、密码加密，请更换

crontab:
    sync_db_metas: "*/5 * * * *" # 每5分钟同步一次远程数据库库表元数据到本地数据库

# 日志配置
log:
    level: "info" # 日志级别
    root_dir: "./logs" # 日志根目录

# MySQL数据库配置，用于存储goinsight应用数据
database:
    driver: "mysql" # 数据库驱动
    host: "127.0.0.1" # 数据库主机
    port: 3306 # 数据库端口
    database: "goinsight" # 数据库名称
    username: "goinsight_rw" # 数据库用户名
    password: "1234.Com!" # 数据库密码
    charset: "utf8mb4" # 数据库字符集
    max_idle_conns: 64 # 最大空闲连接数
    max_open_conns: 64 # 最大打开连接数
    conn_max_life_time: 3600 # 连接的最大存活时间
    conn_max_idle_time: 3600 # 连接的最大空闲时间

# Redis配置
redis:
    host: "127.0.0.1" # Redis主机
    port: 6379 # Redis端口
    password: "" # Redis密码
    db: 0

# 数据查询配置
das:
    max_execution_time: 600000 # 查询语句最大查询执行时间
    default_return_rows: 100 # 查询默认返回行数
    max_return_rows: 100 # 查询默认最大返回行数

# GitHub's Online Schema-migration Tool for MySQL
# https://github.com/github/gh-ost
ghost:
    path: "/usr/local/bin/gh-ost" # Gh-ost工具路径
    args: # Gh-ost工具参数列表
        [
            "--allow-on-master",
            "--assume-rbr",
            "--initially-drop-ghost-table",
            "--initially-drop-old-table",
            "-initially-drop-socket-file",
            "-exact-rowcount",
            "--approve-renamed-columns",
            "--concurrent-rowcount=false",
            "--chunk-size=800",
        ]

# 消息通知配置，用于工单消息推送
notify:
    notice_url: "http://localhost:8083" # 消息通知和导出工单域名前缀
    wechat:
        enable: true
        webhook: "https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=123.com"
    dingtalk:
        enable: false
        webhook: "https://oapi.dingtalk.com/robot/send?access_token=1234"
        keywords: "goinsight"
    mail:
        enable: false
        username: "xxx@163.com"
        password: "1234.com"
        host: "smtp.163.com"
        port: 465
```

## 启动服务

```bash
./goinsight-linux-amd64 -config config.yaml
```

## 应用库表存储位置
服务启动后，会在下面配置文件中指定的数据库自动生成GoInsight应用使用的表，如果没有生成，请检查日志或确认配置的数据库账号是否可以访问数据库。

```bash
## MySQL数据库配置，用于存储goinsight应用数据
database:
  driver: "mysql"                   # 数据库驱动
  host: "127.0.0.1"                 # 数据库主机
  port: 3306                        # 数据库端口
  database: "goinsight"             # 数据库名称
  username: "goinsight_rw"          # 数据库用户名
  password: "goinsight@1234.Com"    # 数据库密码
  charset: "utf8mb4"                # 数据库字符集
  max_idle_conns: 64                # 最大空闲连接数
  max_open_conns: 64                # 最大打开连接数
  conn_max_life_time: 3600          # 连接的最大存活时间
  conn_max_idle_time: 3600          # 连接的最大空闲时间
```

生成的表如下图：

![image](https://github.com/user-attachments/assets/379d5ca0-3c0f-4b5a-bdb2-88aeb4cd7ec0)
