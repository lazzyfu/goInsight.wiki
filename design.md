**工单流程**

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/lc_gongdan.png)

**SQL执行过程：**

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/lc_zhixing.png)

**生成备份的规则：**

由于pymysqlreplication无法解析binlog中的thread id或pymysql无法trace事务的GTID，因此不能实现精确的备份，导致备份的结果可能包含了其他的备份数据（但一定包含了回滚的数据），为了尽量保证备份的精确，做了如下调整：

```text
备份流程>>
>获取执行事务前的start_pos
>执行事务
>获取执行事务后的end_pos
>获取执行事务SQL的database，命名为：only_schema
>获取执行事务SQL的table，命名为：only_table
>获取执行事务SQL的影响行数affected_row

过滤规则>>
>通过start_pos和end_pos定位包含该事务的binlog的范围
>通过only_schema和only_table过滤该范围内的binlog的数据，找出该事务SQL修改表的数据
>通过GTID进行分组
>根据affected_row对GTID分组后的事务行进行匹配，找出符合的回滚SQL

若是存在相同的，即生成的数据，按照GTID进行排序。恢复时，只需要人工简单核对下，即可手动回滚
```

**回滚数据的存放：**

默认存储在表里，点击：`结果` 按钮即可查看，若是回滚的SQL太大（依据：max_allowed_packet），会自动生成一个文件进行保存