* [审核参数](#)
	* 1.1. [MAX_TABLE_NAME_LENGTH](#MAX_TABLE_NAME_LENGTH)
	* 1.2. [CHECK_TABLE_COMMENT](#CHECK_TABLE_COMMENT)
	* 1.3. [TABLE_COMMENT_LENGTH](#TABLE_COMMENT_LENGTH)
	* 1.4. [CHECK_IDENTIFIER](#CHECK_IDENTIFIER)
	* 1.5. [CHECK_IDENTIFER_KEYWORD](#CHECK_IDENTIFER_KEYWORD)
	* 1.6. [CHECK_TABLE_CHARSET](#CHECK_TABLE_CHARSET)
	* 1.7. [TABLE_SUPPORT_CHARSET](#TABLE_SUPPORT_CHARSET)
	* 1.8. [CHECK_TABLE_ENGINE](#CHECK_TABLE_ENGINE)
	* 1.9. [TABLE_SUPPORT_ENGINE](#TABLE_SUPPORT_ENGINE)
	* 1.10. [ENABLE_PARTITION_TABLE](#ENABLE_PARTITION_TABLE)
	* 1.11. [CHECK_TABLE_PRIMARY_KEY](#CHECK_TABLE_PRIMARY_KEY)
	* 1.12. [TABLE_AT_LEAST_ONE_COLUMN](#TABLE_AT_LEAST_ONE_COLUMN)
	* 1.13. [CHECK_TABLE_AUDIT_TYPE_COLUMNS](#CHECK_TABLE_AUDIT_TYPE_COLUMNS)
	* 1.14. [ENABLE_CREATE_TABLE_AS](#ENABLE_CREATE_TABLE_AS)
	* 1.15. [ENABLE_CREATE_TABLE_LIKE](#ENABLE_CREATE_TABLE_LIKE)
	* 1.16. [ENABLE_FOREIGN_KEY](#ENABLE_FOREIGN_KEY)
	* 1.17. [CHECK_TABLE_AUTOINCREMENT_INIT_VALUE](#CHECK_TABLE_AUTOINCREMENT_INIT_VALUE)
	* 1.18. [ENABLE_CREATE_VIEW](#ENABLE_CREATE_VIEW)
	* 1.19. [MAX_COLUMN_NAME_LENGTH](#MAX_COLUMN_NAME_LENGTH)
	* 1.20. [CHECK_COLUMN_CHARSET](#CHECK_COLUMN_CHARSET)
	* 1.21. [CHECK_COLUMN_COMMENT](#CHECK_COLUMN_COMMENT)
	* 1.22. [COLUMN_MAX_CHAR_LENGTH](#COLUMN_MAX_CHAR_LENGTH)
	* 1.23. [MAX_VARCHAR_LENGTH](#MAX_VARCHAR_LENGTH)
	* 1.24. [ENABLE_COLUMN_BLOB_TYPE](#ENABLE_COLUMN_BLOB_TYPE)
	* 1.25. [ENABLE_COLUMN_JSON_TYPE](#ENABLE_COLUMN_JSON_TYPE)
	* 1.26. [ENABLE_COLUMN_BIT_TYPE](#ENABLE_COLUMN_BIT_TYPE)
	* 1.27. [ENABLE_COLUMN_TIMESTAMP_TYPE](#ENABLE_COLUMN_TIMESTAMP_TYPE)
	* 1.28. [CHECK_PRIMARYKEY_USE_BIGINT](#CHECK_PRIMARYKEY_USE_BIGINT)
	* 1.29. [CHECK_PRIMARYKEY_USE_UNSIGNED](#CHECK_PRIMARYKEY_USE_UNSIGNED)
	* 1.30. [CHECK_PRIMARYKEY_USE_AUTO_INCREMENT](#CHECK_PRIMARYKEY_USE_AUTO_INCREMENT)
	* 1.31. [ENABLE_COLUMN_NOT_NULL](#ENABLE_COLUMN_NOT_NULL)
	* 1.32. [ENABLE_COLUMN_TIME_NULL](#ENABLE_COLUMN_TIME_NULL)
	* 1.33. [CHECK_COLUMN_DEFAULT_VALUE](#CHECK_COLUMN_DEFAULT_VALUE)
	* 1.34. [CHECK_COLUMN_FLOAT_DOUBLE](#CHECK_COLUMN_FLOAT_DOUBLE)
	* 1.35. [ENABLE_COLUMN_TYPE_CHANGE](#ENABLE_COLUMN_TYPE_CHANGE)
	* 1.36. [ENABLE_COLUMN_CHANGE_COLUMN_NAME](#ENABLE_COLUMN_CHANGE_COLUMN_NAME)
	* 1.37. [ENABLE_COLUMN_TYPE_CHANGE_COMPATIBLE](#ENABLE_COLUMN_TYPE_CHANGE_COMPATIBLE)
	* 1.38. [CHECK_UNIQ_INDEX_PREFIX](#CHECK_UNIQ_INDEX_PREFIX)
	* 1.39. [CHECK_SECONDARY_INDEX_PREFIX](#CHECK_SECONDARY_INDEX_PREFIX)
	* 1.40. [CHECK_FULLTEXT_INDEX_PREFIX](#CHECK_FULLTEXT_INDEX_PREFIX)
	* 1.41. [UNQI_INDEX_PREFIX](#UNQI_INDEX_PREFIX)
	* 1.42. [SECONDARY_INDEX_PREFIX](#SECONDARY_INDEX_PREFIX)
	* 1.43. [FULLTEXT_INDEX_PREFIX](#FULLTEXT_INDEX_PREFIX)
	* 1.44. [SECONDARY_INDEX_MAX_KEY_PARTS](#SECONDARY_INDEX_MAX_KEY_PARTS)
	* 1.45. [PRIMARYKEY_MAX_KEY_PARTS](#PRIMARYKEY_MAX_KEY_PARTS)
	* 1.46. [MAX_INDEX_KEYS](#MAX_INDEX_KEYS)
	* 1.47. [ENABLE_INDEX_RENAME](#ENABLE_INDEX_RENAME)
	* 1.48. [ENABLE_DROP_COLS](#ENABLE_DROP_COLS)
	* 1.49. [ENABLE_DROP_INDEXES](#ENABLE_DROP_INDEXES)
	* 1.50. [ENABLE_DROP_PRIMARYKEY](#ENABLE_DROP_PRIMARYKEY)
	* 1.51. [ENABLE_DROP_TABLE](#ENABLE_DROP_TABLE)
	* 1.52. [ENABLE_TRUNCATE_TABLE](#ENABLE_TRUNCATE_TABLE)
	* 1.53. [ENABLE_RENAME_TABLE_NAME](#ENABLE_RENAME_TABLE_NAME)
	* 1.54. [ENABLE_MYSQL_MERGE_ALTER_TABLE](#ENABLE_MYSQL_MERGE_ALTER_TABLE)
	* 1.55. [ENABLE_TIDB_MERGE_ALTER_TABLE](#ENABLE_TIDB_MERGE_ALTER_TABLE)
	* 1.56. [DML_MUST_HAVE_WHERE](#DML_MUST_HAVE_WHERE)
	* 1.57. [DML_DISABLE_LIMIT](#DML_DISABLE_LIMIT)
	* 1.58. [DML_DISABLE_ORDERBY](#DML_DISABLE_ORDERBY)
	* 1.59. [DML_DISABLE_SUBQUERY](#DML_DISABLE_SUBQUERY)
	* 1.60. [CHECK_DML_JOIN_WITH_ON](#CHECK_DML_JOIN_WITH_ON)
	* 1.61. [EXPLAIN_RULE](#EXPLAIN_RULE)
	* 1.62. [MAX_AFFECTED_ROWS](#MAX_AFFECTED_ROWS)
	* 1.63. [MAX_INSERT_ROWS](#MAX_INSERT_ROWS)
	* 1.64. [DISABLE_REPLACE](#DISABLE_REPLACE)
	* 1.65. [DISABLE_INSERT_INTO_SELECT](#DISABLE_INSERT_INTO_SELECT)
	* 1.66. [DISABLE_ON_DUPLICATE](#DISABLE_ON_DUPLICATE)
	* 1.67. [DISABLE_AUDIT_DML_TABLES](#DISABLE_AUDIT_DML_TABLES)
	* 1.68. [DISABLE_AUDIT_DDL_TABLES](#DISABLE_AUDIT_DDL_TABLES)

##  1. <a name=''></a>审核参数
###  1.1. <a name='MAX_TABLE_NAME_LENGTH'></a>MAX_TABLE_NAME_LENGTH

描述: 检查表名的长度

默认值: 32

可选值: 1~64

###  1.2. <a name='CHECK_TABLE_COMMENT'></a>CHECK_TABLE_COMMENT

描述: 检查表是否有注释

默认值: true

可选值: true/false

###  1.3. <a name='TABLE_COMMENT_LENGTH'></a>TABLE_COMMENT_LENGTH

描述: 表的注释长度

默认值: 64

可选值: 1~512

###  1.4. <a name='CHECK_IDENTIFIER'></a>CHECK_IDENTIFIER

描述: 对象名必须使用字符串范围，匹配正则[a-zA-Z0-9_]

默认值: true

可选值: true/false

###  1.5. <a name='CHECK_IDENTIFER_KEYWORD'></a>CHECK_IDENTIFER_KEYWORD

描述: 对象名是否可以使用关键字

默认值: false

可选值: true/false

###  1.6. <a name='CHECK_TABLE_CHARSET'></a>CHECK_TABLE_CHARSET

描述: 是否检查表的字符集和排序规则

默认值: true

可选值: true/false

###  1.7. <a name='TABLE_SUPPORT_CHARSET'></a>TABLE_SUPPORT_CHARSET

描述: 表支持的字符集

默认值: [{"charset": "utf8", "recommend": "utf8_general_ci"}, {"charset": "utf8mb4", "recommend": "utf8mb4_general_ci"}]

可选值: DB支持的字符集

CASE:
```sql
default character set utf8mb4 collate utf8mb4_general_ci
```

###  1.8. <a name='CHECK_TABLE_ENGINE'></a>CHECK_TABLE_ENGINE

描述: 是否检查表的存储引擎

默认值: true

可选值: true/false

###  1.9. <a name='TABLE_SUPPORT_ENGINE'></a>TABLE_SUPPORT_ENGINE

描述: 表支持的存储引擎

默认值: ["InnoDB"]

可选值: DB支持的存储引擎

CASE:
```sql
ENGINE=InnoDB
```

###  1.10. <a name='ENABLE_PARTITION_TABLE'></a>ENABLE_PARTITION_TABLE

描述: 是否启用分区表

默认值: false

可选值: true/false

###  1.11. <a name='CHECK_TABLE_PRIMARY_KEY'></a>CHECK_TABLE_PRIMARY_KEY

描述: 检查表是否有主键

默认值: true

可选值: true/false

###  1.12. <a name='TABLE_AT_LEAST_ONE_COLUMN'></a>TABLE_AT_LEAST_ONE_COLUMN

描述: 表至少要有一列，语法默认支持，调整参数无效

默认值: true

可选值: true/false

###  1.13. <a name='CHECK_TABLE_AUDIT_TYPE_COLUMNS'></a>CHECK_TABLE_AUDIT_TYPE_COLUMNS

描述: 是否启用审计类型的字段检查，不检查字段名，仅检测字段定义是否符合要求，审计字段一般为`创建时间`/`更新时间`字段。

默认值: false

可选值: true/false

CASE：
```sql
CREATED_AT datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
UPDATED_AT datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间'
```

###  1.14. <a name='ENABLE_CREATE_TABLE_AS'></a>ENABLE_CREATE_TABLE_AS

描述: 是否允许create table as语法

默认值: false

可选值: true/false

###  1.15. <a name='ENABLE_CREATE_TABLE_LIKE'></a>ENABLE_CREATE_TABLE_LIKE

描述: 是否允许create table like语法

默认值: false

可选值: true/false

###  1.16. <a name='ENABLE_FOREIGN_KEY'></a>ENABLE_FOREIGN_KEY

描述: 是否启用外键

默认值: false

可选值: true/false

###  1.17. <a name='CHECK_TABLE_AUTOINCREMENT_INIT_VALUE'></a>CHECK_TABLE_AUTOINCREMENT_INIT_VALUE

描述: 检查建表是自增列初始值是否为1

默认值: true

可选值: true/false

###  1.18. <a name='ENABLE_CREATE_VIEW'></a>ENABLE_CREATE_VIEW

描述: 是否支持创建和使用视图

默认值: true

可选值: true/false

###  1.19. <a name='MAX_COLUMN_NAME_LENGTH'></a>MAX_COLUMN_NAME_LENGTH

描述: 列名的长度

默认值: 32

可选值: 1~64

###  1.20. <a name='CHECK_COLUMN_CHARSET'></a>CHECK_COLUMN_CHARSET

描述: 是否检查列的字符集

默认值: true

可选值: true/false

###  1.21. <a name='CHECK_COLUMN_COMMENT'></a>CHECK_COLUMN_COMMENT

描述: 是否检查列的注释

默认值: true

可选值: true/false

###  1.22. <a name='COLUMN_MAX_CHAR_LENGTH'></a>COLUMN_MAX_CHAR_LENGTH

描述: char长度大于N的时候需要改为varchar

默认值: 64

可选值: 1~254

###  1.23. <a name='MAX_VARCHAR_LENGTH'></a>MAX_VARCHAR_LENGTH

描述: 最大允许定义的varchar长度

默认值: 65534

可选值: 1~65534

###  1.24. <a name='ENABLE_COLUMN_BLOB_TYPE'></a>ENABLE_COLUMN_BLOB_TYPE

描述: 是否允许列的类型为BLOB/TEXT

默认值: true

可选值: true/false

###  1.25. <a name='ENABLE_COLUMN_JSON_TYPE'></a>ENABLE_COLUMN_JSON_TYPE

是否允许列的类型为JSON

默认值: true

可选值: true/false

###  1.26. <a name='ENABLE_COLUMN_BIT_TYPE'></a>ENABLE_COLUMN_BIT_TYPE

描述: 是否允许列的类型为BIT

默认值: true

可选值: true/false

###  1.27. <a name='ENABLE_COLUMN_TIMESTAMP_TYPE'></a>ENABLE_COLUMN_TIMESTAMP_TYPE

描述: 是否允许列的类型为TIMESTAMP

默认值: false

可选值: true/false

###  1.28. <a name='CHECK_PRIMARYKEY_USE_BIGINT'></a>CHECK_PRIMARYKEY_USE_BIGINT

描述: 主键是否为bigint

默认值: true

可选值: true/false

###  1.29. <a name='CHECK_PRIMARYKEY_USE_UNSIGNED'></a>CHECK_PRIMARYKEY_USE_UNSIGNED

描述: 主键bigint是否为unsigned

默认值: true

可选值: true/false

###  1.30. <a name='CHECK_PRIMARYKEY_USE_AUTO_INCREMENT'></a>CHECK_PRIMARYKEY_USE_AUTO_INCREMENT

描述: 主键是否定义为自增

默认值: true

可选值: true/false

###  1.31. <a name='ENABLE_COLUMN_NOT_NULL'></a>ENABLE_COLUMN_NOT_NULL

描述: 列是否定义为NOT NULL

默认值: true

可选值: true/false

###  1.32. <a name='ENABLE_COLUMN_TIME_NULL'></a>ENABLE_COLUMN_TIME_NULL

描述: 是否允许时间类型定义为NULL

默认值: true

可选值: true/false

###  1.33. <a name='CHECK_COLUMN_DEFAULT_VALUE'></a>CHECK_COLUMN_DEFAULT_VALUE

描述: 列必须要有默认值

默认值: true

可选值: true/false

###  1.34. <a name='CHECK_COLUMN_FLOAT_DOUBLE'></a>CHECK_COLUMN_FLOAT_DOUBLE

描述: 将float/double转成int/bigint/decimal等

默认值: true

可选值: true/false

###  1.35. <a name='ENABLE_COLUMN_TYPE_CHANGE'></a>ENABLE_COLUMN_TYPE_CHANGE

描述: 是否允许变更列类型

默认值: false

可选值: true/false

###  1.36. <a name='ENABLE_COLUMN_CHANGE_COLUMN_NAME'></a>ENABLE_COLUMN_CHANGE_COLUMN_NAME

描述: 是否允许CHANGE列名操作

默认值: false

可选值: true/false

###  1.37. <a name='ENABLE_COLUMN_TYPE_CHANGE_COMPATIBLE'></a>ENABLE_COLUMN_TYPE_CHANGE_COMPATIBLE

描述: 是否开启CHANGE列类型兼容模式；开启后，允许同一类型，不同长度变更且变更后的长度必须大于变更前的长度的操作。允许操作举例: tinyint-> int、int->bigint、char->varchar 不允许操作举例：int -> tinyint、
varchar -> char。ENABLE_COLUMN_TYPE_CHANGE_COMPATIBLE设置为true的同时需要设置ENABLE_COLUMN_TYPE_CHANGE=false才生效。

默认值: false

可选值: true/false

###  1.38. <a name='CHECK_UNIQ_INDEX_PREFIX'></a>CHECK_UNIQ_INDEX_PREFIX

描述: 是否检查唯一索引前缀,如唯一索引必须以uniq_为前缀

默认值: true

可选值: true/false

###  1.39. <a name='CHECK_SECONDARY_INDEX_PREFIX'></a>CHECK_SECONDARY_INDEX_PREFIX

描述: 是否检查二级索引前缀,如普通索引必须以idx_为前缀

默认值: true

可选值: true/false

###  1.40. <a name='CHECK_FULLTEXT_INDEX_PREFIX'></a>CHECK_FULLTEXT_INDEX_PREFIX

描述: 是否检查全文索引前缀,如全文索引必须以full_为前缀

默认值: true

可选值: true/false

###  1.41. <a name='UNQI_INDEX_PREFIX'></a>UNQI_INDEX_PREFIX

描述: 定义唯一索引前缀，不区分大小写

默认值: UNIQ_

###  1.42. <a name='SECONDARY_INDEX_PREFIX'></a>SECONDARY_INDEX_PREFIX

描述: 定义二级索引前缀，不区分大小写

默认值: IDX_

###  1.43. <a name='FULLTEXT_INDEX_PREFIX'></a>FULLTEXT_INDEX_PREFIX

描述: 定义全文索引前缀，不区分大小写

默认值: FULL_

###  1.44. <a name='SECONDARY_INDEX_MAX_KEY_PARTS'></a>SECONDARY_INDEX_MAX_KEY_PARTS

描述: 组成二级索引的列数不能超过指定的个数,包括唯一索引

默认值: 8

###  1.45. <a name='PRIMARYKEY_MAX_KEY_PARTS'></a>PRIMARYKEY_MAX_KEY_PARTS

描述: 组成主键索引的列数不能超过指定的个数

默认值: 1

###  1.46. <a name='MAX_INDEX_KEYS'></a>MAX_INDEX_KEYS

描述: 最多有N个索引,包括唯一索引/二级索引

默认值: 12

###  1.47. <a name='ENABLE_INDEX_RENAME'></a>ENABLE_INDEX_RENAME

描述: 是否允许rename索引名

默认值: false

可选值: true/false

###  1.48. <a name='ENABLE_DROP_COLS'></a>ENABLE_DROP_COLS

描述: 是否允许DROP列

默认值: true

可选值: true/false

###  1.49. <a name='ENABLE_DROP_INDEXES'></a>ENABLE_DROP_INDEXES

描述: 是否允许DROP索引

默认值: true

可选值: true/false

###  1.50. <a name='ENABLE_DROP_PRIMARYKEY'></a>ENABLE_DROP_PRIMARYKEY

描述: 是否允许DROP主键

默认值: false

可选值: true/false

###  1.51. <a name='ENABLE_DROP_TABLE'></a>ENABLE_DROP_TABLE

描述: 是否允许DROP TABLE

默认值: true

可选值: true/false

###  1.52. <a name='ENABLE_TRUNCATE_TABLE'></a>ENABLE_TRUNCATE_TABLE

描述: 是否允许TRUNCATE TABLE

默认值: true

可选值: true/false

###  1.53. <a name='ENABLE_RENAME_TABLE_NAME'></a>ENABLE_RENAME_TABLE_NAME

描述: 是否允许rename表名

默认值: false

可选值: true/false

###  1.54. <a name='ENABLE_MYSQL_MERGE_ALTER_TABLE'></a>ENABLE_MYSQL_MERGE_ALTER_TABLE

描述: MySQL同一个表的多个ALTER是否合并为单条语句

默认值: true

可选值: true/false

###  1.55. <a name='ENABLE_TIDB_MERGE_ALTER_TABLE'></a>ENABLE_TIDB_MERGE_ALTER_TABLE

描述: TiDB同一个表的多个ALTER是否合并为单条语句

默认值: false

可选值: true/false

###  1.56. <a name='DML_MUST_HAVE_WHERE'></a>DML_MUST_HAVE_WHERE

描述: DML语句必须有where条件

默认值: true

可选值: true/false

###  1.57. <a name='DML_DISABLE_LIMIT'></a>DML_DISABLE_LIMIT

描述: DML语句中不允许有LIMIT

默认值: true

可选值: true/false

###  1.58. <a name='DML_DISABLE_ORDERBY'></a>DML_DISABLE_ORDERBY

描述: DML语句中不允许有orderby

默认值: true

可选值: true/false

###  1.59. <a name='DML_DISABLE_SUBQUERY'></a>DML_DISABLE_SUBQUERY

描述: DML语句不能有子查询

默认值: true

可选值: true/false

###  1.60. <a name='CHECK_DML_JOIN_WITH_ON'></a>CHECK_DML_JOIN_WITH_ON

描述: DML的JOIN语句必须有ON语句

默认值: true

可选值: true/false

###  1.61. <a name='EXPLAIN_RULE'></a>EXPLAIN_RULE

描述: explain判断受影响行数时使用的规则("first", "max")。 "first": 使用第一行的explain结果作为受影响行数, "max": 使用explain结果中的最大值作为受影响行数

默认值: first

可选值: first/max

###  1.62. <a name='MAX_AFFECTED_ROWS'></a>MAX_AFFECTED_ROWS

描述: 最大影响行数，默认100

默认值: 100

###  1.63. <a name='MAX_INSERT_ROWS'></a>MAX_INSERT_ROWS

描述: 一次最多允许insert的行, eg: insert into tbl(col,...) values(row1), (row2)...

默认值: 100

###  1.64. <a name='DISABLE_REPLACE'></a>DISABLE_REPLACE

描述: 是否禁用replace语句

默认值: true

可选值: true/false

###  1.65. <a name='DISABLE_INSERT_INTO_SELECT'></a>DISABLE_INSERT_INTO_SELECT

描述: 是否禁用insert/replace into select语法

默认值: true

可选值: true/false

###  1.66. <a name='DISABLE_ON_DUPLICATE'></a>DISABLE_ON_DUPLICATE

描述: 是否禁止insert on duplicate语法

默认值: true

可选值: true/false

###  1.67. <a name='DISABLE_AUDIT_DML_TABLES'></a>DISABLE_AUDIT_DML_TABLES

适用场景: 多个库直接数据同步的主备表

描述: 禁止对指定的表进行DML审核

默认值: 空

配置例子:
```json
"DISABLE_AUDIT_DML_TABLES": [
    {
        "DB": "test",
        "Tables": [
            "t1",
            "t2"
        ],
        "Reason": "xxx业务研发禁止审核和提交,请联系xxx"
    }
]
```

###  1.68. <a name='DISABLE_AUDIT_DDL_TABLES'></a>DISABLE_AUDIT_DDL_TABLES

适用场景: 多个库直接数据同步的主备表

描述: 禁止对指定的表进行DDL审核

默认值: 空

配置例子:
```json
"DISABLE_AUDIT_DDL_TABLES": [
    {
        "DB": "test",
        "Tables": [
            "t1"
        ],
        "Reason": "xxx业务研发禁止审核和提交,请联系xxx"
    },
    {
        "DB": "test1",
        "Tables": [
            "c1",
            "c2"
        ],
        "Reason": "xxx业务研发禁止审核和提交,请联系xxx"
    }
]
```