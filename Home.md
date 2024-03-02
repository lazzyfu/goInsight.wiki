## 目录导航
- [功能预览](https://github.com/lazzyfu/goInsight/wiki/Feature-Preview)
- [部署服务](https://github.com/lazzyfu/goInsight/wiki/Service-Deployment)
- [配置数据库](https://github.com/lazzyfu/goInsight/wiki/DB-Config)
- [使用工单](#)
  - [DDL/DML工单](https://github.com/lazzyfu/goInsight/wiki/DDL-DML-Work-Order)
  - [数据导出工单](https://github.com/lazzyfu/goInsight/wiki/Export-Work-Order)
- [数据查询](https://github.com/lazzyfu/goInsight/wiki/Data-Access-Service)
- [二次开发](https://github.com/lazzyfu/goInsight/wiki/Development)

## 系统拓扑
> 快速理解系统设计和实现

![image](https://github.com/lazzyfu/goInsight/assets/14190782/23670d84-13ec-4da7-b733-8cf7e39fcf63)

## 支持数据库
| 数据库     | 版本   | 功能                                                                                                                                                                                                                                                                    |
| ---------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MySQL      | > 5.6  | &#9745; DDL工单 <br> &#9745; DML工单 <br> &#9745; 导出工单 <br> &#9745; 数据查询 <br> &#9745; DML回滚 <br> &#9745; gh-ost     |
| 华为云RDS  | > 5.6  | &#9745; DDL工单 <br> &#9745; DML工单 <br> &#9745; 导出工单 <br> &#9745; 数据查询 <br> &#9745; DML回滚 <br> &#9745; gh-ost     |
| 阿里云RDS  | > 5.6  | &#9745; DDL工单 <br> &#9745; DML工单 <br> &#9745; 导出工单 <br> &#9745; 数据查询 <br> &#9745; DML回滚 <br> &#9745; gh-ost     |
| AWS Aurora | > 5.7  | &#9745; DDL工单 <br> &#9745; DML工单 <br> &#9745; 导出工单 <br> &#9745; 数据查询 <br> &#9745; DML回滚 <br> &#9745; gh-ost     |
| TiDB       | > 4.0  | &#9745; DDL工单 <br> &#9745; DML工单 <br> &#9745; 导出工单 <br> &#9745; 数据查询 <br> &#9745; DML回滚 <br> &#9745; Online DDL |
| Clickhouse | > 18.1 | &#9744; DDL工单 <br> &#9744; DML工单 <br> &#9744; 导出工单 <br> &#9745; 数据查询  
