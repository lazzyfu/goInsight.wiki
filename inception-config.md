### Inception配置

***

docker默认集成了inception服务
> Inception的默认安装位置：/opt/inception

> Inception配置文件位置：/etc/inception.cnf

请务必按照自己业务需求，对inception的配置文件进行修改，然后重启inception服务

当然，你也可以编辑settings.py文件，指定外部的inception
```python
# inception服务地址
INCEPTION_HOST = '127.0.0.1'
INCEPTION_PORT = 6033

# inception备份功能数据库地址
# 和inception配置文件中指定的inception_remote_backup_host、inception_remote_system_user、inception_remote_backup_port
# inception_remote_system_password一致
INCEPTION_BACKUP_HOST = '127.0.0.1'
INCEPTION_BACKUP_USER = 'root'
INCEPTION_BACKUP_PASSWORD = '123.com'
INCEPTION_BACKUP_PORT = 3306
```

### 需知

何时不生成备份
* update ... join语法（貌似inception不支持此类语句）
* DML语句修改数据超过2000行时（主要是避免inception拉取大量备份产生错误）

### Inception推荐配置

```bash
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