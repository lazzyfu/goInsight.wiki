`DDL工单`用于表结构变更操作，`DML工单`用于数据变更操作。

## 限制
1. 支持MySQL、TiDB、类MySQL数据库，如云RDS、Aurora等，MySQL版本要求大于5.6，TiDB版本要求大于4.0。
2. 单个工单最大支持提交2048条SQL语句。
3. MySQL DML支持自动生成回滚SQL；DDL表结构变更自动使用gh-ost执行。
4. TiDB DML不支持生成回滚SQL；TiDB原生支持Online DDL。