## 目录导航
- [系统拓扑](#系统拓扑)
- [支持数据库](#支持数据库)
- [功能预览](https://github.com/lazzyfu/goInsight/wiki/Feature-Preview)
- [部署和升级](https://github.com/lazzyfu/goInsight/wiki/Service-Deployment)
- [配置数据库](https://github.com/lazzyfu/goInsight/wiki/DB-Config)
- [使用工单](#)
  - [DDL/DML工单](https://github.com/lazzyfu/goInsight/wiki/DDL-DML-Work-Order)
  - [数据导出工单](https://github.com/lazzyfu/goInsight/wiki/Export-Work-Order)
- [数据查询](https://github.com/lazzyfu/goInsight/wiki/Data-Access-Service)
- [二次开发](https://github.com/lazzyfu/goInsight/wiki/Development)

## 系统拓扑
![image](https://github.com/lazzyfu/goInsight/assets/14190782/d11f8f65-7799-43bb-adce-80e075136c8f)

## 支持数据库
| 数据库                               | 版本   | 功能                                                                                                                          |
| ------------------------------------ | ------ | ----------------------------------------------------------------------------------------------------------------------------- |
| MySQL/华为云RDS/阿里云RDS/AWS Aurora等 | > 5.6  | &#9745; DDL/DML工单 <br> &#9745; 导出工单 <br> &#9745; 数据查询 <br> &#9745; DML回滚 <br> &#9745; gh-ost     |
| TiDB                                 | > 4.0  | &#9745; DDL/DML工单 <br> &#9745; 导出工单 <br> &#9745; 数据查询 <br> &#9744; DML回滚 <br> &#9745; Online DDL（TiDB原生支持） |
| Clickhouse                           | > 18.1 | &#9744; DDL/DML工单 <br> &#9744; 导出工单 <br> &#9745; 数据查询                                              |
