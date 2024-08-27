# 目录
- [介绍](#介绍)
- [提交导出工单](#提交导出工单)
- [工单列表](#工单列表)
- [工单详情](#工单详情)
- [生成执行任务](#生成执行任务)
- [执行任务](#执行任务)
- [执行结果](#执行结果)
- [消息通知](#消息通知)

# 内容
## 介绍
当需要以XLSX/CSV格式提供数据给第三方人员。用户可提交`数据导出`工单，工单审批通过后，系统将数据库数据批量导出为`XLSX`或`CSV`格式，导出过程以`流式`形式写入到文件。同时系统自动对导出文件进行`加密`和`压缩`，并发送文件消息给`申请人`。

## 提交导出工单
> [!IMPORTANT]
> 导出工单仅检查是否为SELECT语句，不检查正确性，请确保提交的SQL能正确执行。

要求提交SQL必须是SELECT语句，单次最多支持提交2048条SELECT语句，导出海量数据前，请确保磁盘空间足够，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/31c1a4a6-ee1b-4594-8785-8caa2b34e19c)

## 工单列表

提交完成后，系统会自动跳转到工单列表页面，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/39640563-733b-4015-8cc7-3a171c565b75)

## 工单详情

点击工单标题，进入工单详情，所有审核人审核通过后，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/03325bde-d86e-4824-aea6-e4dac8aea04a)

## 生成执行任务

审批通过后，状态为`已批准`，由工单`执行人`点击`执行工单`，系统会自动拆分SQL，为每条SQL生成一个执行任务，然后跳转到任务执行页面.

## 执行任务
> [!IMPORTANT]
> 每条SELECT语句生成一个导出文件。

您可以点击`全部执行`，也可以`单个任务执行`，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/2581d399-fe2e-4b90-80c0-c5d6b68b98de)

## 执行结果

点击`结果`，您可以查看当前导出工单的执行信息，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/98965bc4-a444-4b8f-8fa4-191ce6ad7613)

## 消息通知

申请人会收到包含导出文件信息的通知，如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/512c92e2-8fcf-4ad0-be4b-6a0c1f370708)

