## SQL执行过程：

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/lc_zhixing.png)

## 要求
1. 必须开启binlog
2. 主库要配置server_id
3. ROW模式

## 限制
更新行数大于100W时，不会生成回滚语句（这种情况感觉已经没必要了）
当回滚的SQL较大时，超过了max_allowed_packet，会自动生成一个文件进行保存

## 如何回滚
开发或者DBA等人员，自行copy生成的回滚语句，手动提交回滚工单，进行回滚即可