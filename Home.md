## 目录导航
- [系统拓扑](#系统拓扑)
- [功能预览](https://github.com/lazzyfu/goInsight/wiki/Feature-Preview)
- [快速部署和升级](https://github.com/lazzyfu/goInsight/wiki/Service-Deployment)
- [如何配置config.yaml](https://github.com/lazzyfu/goInsight/wiki/Config)
- [配置审核/查询数据库实例](https://github.com/lazzyfu/goInsight/wiki/DB-Config)
  - [审核参数](https://github.com/lazzyfu/goInsight/wiki/Syntax-Inspect-Parameters)
  - [审核规则](https://github.com/lazzyfu/goInsight/wiki/Syntax-Inspect-Rules)
  - [审核最佳实践](https://github.com/lazzyfu/goInsight/wiki/Syntax-Inspect-Practice)
- [使用工单](#)
  - [MySQL-Online-DDL](https://github.com/lazzyfu/goInsight/wiki/MySQL-Online-DDL)
  - [使用DDL/DML工单](https://github.com/lazzyfu/goInsight/wiki/DDL-DML-Work-Order)
  - [使用数据导出工单](https://github.com/lazzyfu/goInsight/wiki/Export-Work-Order)
- [数据查询](https://github.com/lazzyfu/goInsight/wiki/Data-Access-Service)
- [二次开发](https://github.com/lazzyfu/goInsight/wiki/Development)

## 系统拓扑
![image](https://github.com/lazzyfu/goInsight/assets/14190782/d11f8f65-7799-43bb-adce-80e075136c8f)

## 开发框架
* 前端：使用vue开发语言，集成vue ant design框架
* 后端：使用golang开发语言，集成gin框架
* 语法解析器：tidb parser