### 数据导出功能
***

* 使用openpyxl模块，支持海量数据的导出
* 支持编码：utf-8和gbk
* 支持压缩和加密，随机生成12位加密密码
* 支持邮件推送
* 支持Leader核DBA用户角色点击生成文件
* 支持SQL语法错误提示（建议提前验证select语句的正确）
* 支持生成excel标题（select username as '用户名'），标题会为：用户名，否则为：username
* 当生成的文件小于20MB时，邮件自动推送附件到相关人员的邮箱，否则只推送提示，需登录下载文件

如图：
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/export-1.png)
![](https://github.com/lazzyfu/AuditSQL/blob/master/media/gif/export-2.png)