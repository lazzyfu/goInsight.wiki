## Inception安装
用于语法检查，请自行安装inception，该软件包在documents/inception-master.zip

由于Inception源码的闭源，因此会逐步替换掉Inception。但目前仍使用Inception作为语法检查，未使用到Inception的其他功能

```bash
# 最好选择centos6系统
yum install gcc gcc-c++ cmake bison openssl-devel ncurses-devel –y
unzip inception-master.zip
cd inception-master
./inception_build.sh debug [Xcode]

# 启动
Inception --defaults-file=/etc/inception.cnf &
```

## Inception配置
vim /data/web/opsql/config/config.py

```python
# 配置Inception
# 用于语法检查
INCEPTION = {
    'inception_host': '10.10.1.202',
    'inception_port': 6033
}
```

**推荐的Inception配置**

vim /etc/inception.cnf
```txt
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