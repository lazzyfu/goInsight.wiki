# DDL/DML工单
## 介绍
当用户需要变更数据库表结构、数据时，用户可提交`DDL工单`或`DML工单`。
* `DDL工单`用于表结构变更操作
* `DML工单`用于数据变更操作。

## 限制
1. 支持MySQL、TiDB、类MySQL数据库，如云RDS、Aurora等，MySQL版本要求大于5.6，TiDB版本要求大于4.0。
2. 单个工单最大支持提交2048条SQL语句。
3. MySQL DML支持自动生成回滚SQL；DDL表结构变更自动使用gh-ost执行。
4. TiDB DML不支持生成回滚SQL；TiDB原生支持Online DDL。

## 配置数据库实例
需配置数据库实例为主节点（可写节点），配置方法请参考：[数据库实例](https://github.com/lazzyfu/goInsight/wiki/DB-Config)

## 提交工单

### 提交DDL工单

![image](https://github.com/lazzyfu/goInsight/assets/14190782/c4cf7f31-ce46-4e0a-84c6-72491d64a5a1)

### 提交DML工单

![image](https://github.com/lazzyfu/goInsight/assets/14190782/43b99a87-a5a4-4956-b525-8adcfe6abcff)

## 工单列表

![image](https://github.com/lazzyfu/goInsight/assets/14190782/d17f9121-ab31-40e6-aecf-cac773bf07e1)

## 工单详情
> [!TIP]
> 展示的工单已经通过审核，工单内容部分关键字会高亮，用于提醒审核人。

### DDL工单详情

![image](https://github.com/lazzyfu/goInsight/assets/14190782/870c14bc-0a24-439d-9a96-09fa7690b552)

### DML工单详情

![image](https://github.com/lazzyfu/goInsight/assets/14190782/05fbcf38-074c-432b-802b-46ce540cfaa5)

## 生成执行任务

`审批通过`后，状态为`已批准`，由`工单执行人`点击`执行工单`，系统会自动拆分SQL，为每条SQL生成一个执行任务，然后跳转到任务执行页面。

## 执行任务

### 执行DDL工单

![image](https://github.com/lazzyfu/goInsight/assets/14190782/de912765-e9a3-438d-a717-22d9349565ae)

### 执行DML工单

![image](https://github.com/lazzyfu/goInsight/assets/14190782/78951f22-390b-489c-a33e-097f1fc4210b)

## 执行结果

### 执行DDL工单

![image](https://github.com/lazzyfu/goInsight/assets/14190782/f88a9d37-469d-4ca3-901f-6f00a1b208bc)

### 执行DML工单

![image](https://github.com/lazzyfu/goInsight/assets/14190782/524e3c3a-0fd1-45f4-8962-9d2a10029a04)

## 消息通知
> [!TIP]
> 以DML工单为例

![image](https://github.com/lazzyfu/goInsight/assets/14190782/36fd265f-ae34-4364-8300-e20da1b4d58c)

![image](https://github.com/lazzyfu/goInsight/assets/14190782/fc903849-f450-4239-b1ce-3229042cb004)

![image](https://github.com/lazzyfu/goInsight/assets/14190782/d88e74e3-05c3-41ea-b8d1-95d171cd6fda)

![image](https://github.com/lazzyfu/goInsight/assets/14190782/cc4db8d3-5ef1-4b28-8542-dfe5f292801f)



