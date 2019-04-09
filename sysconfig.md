系统配置依赖的配置文件：/data/web/opsql/config/config.py


## 启用邮件通知
用于发送工单流程通知，包括：提交、审批、执行、复核、关闭、回复等工单通知邮件

```python
# 邮箱配置
# 使用有效发送消息推送，可以和钉钉一起使用或单独使用
EMAIL = {
    'enable': True,
    'email_host': 'smtp.exmail.qq.com',
    'email_port': 465,
    'email_host_user': 'xxx@xxx.com',
    'email_host_password': '123.com',
    'email_use_ssl': True
}
```

更改为自己的邮箱，然后重启uwsgi服务。supervisorctl restart uwsgi

## 启用钉钉通知
和邮件的作用一样，仅支持钉钉机器人，可在群组里面@联系人(如果该联系人的手机号正确的话)
```python
# 钉钉通知
# 使用钉钉发送消息推送，可以和邮件一起使用或单独使用
DINGDING = {
    'enable': True,
    'webhook': "https://oapi.dingtalk.com/robot/send?access_token=74fc2cb89dea792"
               "ad276b336dec5e9fed0ee7484791abba93c65f68fxxxx"
}
```

## 启用域名提示
用于邮件或钉钉通知中的域名显示

```python
# 域名配置
# 用于邮件里面的提示
DOMAIN_NAME = {
    'value': 'http://127.0.0.1:8000'
}
```

## 配置Inception
用于语法检查，请自行安装inception，该软件包在documents/inception-master.zip

```python
# 配置Inception
# 用于语法检查
INCEPTION = {
    'inception_host': '10.10.1.202',
    'inception_port': 6033
}

# 推荐的inception配置：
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
inception_enable_column_charset=1
inception_check_autoincrement_name=0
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
inception_osc_check_alter=0
inception_osc_bin_dir=/usr/bin/pt-online-schema-change
inception_max_update_rows=1000000

```

## 配置Gh-ost
用于alter操作，默认启用。否则使用原生的alter语句进行改表（会锁表）

```python
# ALTER操作
# 是否启用Gh-ost工具改表，github地址：https://github.com/github/gh-ost
# Gh-ost工具对MySQL的ALTER操作有效
GHOST_TOOL = {
    'enable': True,
    # 每个参数后面必须跟上空格
    'arguments': "--allow-on-master --assume-rbr  "
                 "--initially-drop-ghost-table "
                 "--initially-drop-old-table  "
                 "-exact-rowcount "
                 "--approve-renamed-columns "
                 "--concurrent-rowcount=false "
                 "--hooks-path=/tmp/hook "
}
```
