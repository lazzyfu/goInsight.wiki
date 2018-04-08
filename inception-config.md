### Inception配置

***

docker默认集成了inception服务
> Inception的默认安装位置：/opt/inception

> Inception配置文件位置：/etc/inception.cnf

请务必按照自己业务需求，对inception的配置文件进行修改，然后重启inception服务

### 须知
何时不生成备份
* update ... join语法（貌似inception不支持此类语句）
* DML语句修改数据超过2000行时（主要是避免inception拉取大量备份产生错误）
