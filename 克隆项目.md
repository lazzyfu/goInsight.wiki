## 克隆项目

在部署之前需要先获取项目代码

命令如下：

```bash
mkdir /data/www
git clone https://github.com/lazzyfu/YaSQL.git yasql
```

## 目录结构说明
```bash
yasql
├── example_pic                    # 项目根目录
│   ├── commit.png
│   ├── detail.png
│   ├── execute_detail.png
│   ├── execute.png
│   ├── execute_result.png
│   ├── list.png
│   ├── msg_audit.png
│   ├── msg_commit.png
│   ├── msg_execute.png
│   └── msg_finish.png
├── LICENSE
├── README.md
├── yasql                          # 后端代码目录
│   ├── apps
│   ├── config.py                  # django系统配置文件，mysql/redis/goInception/gh-ost/ldap/消息等
│   ├── __init__.py
│   ├── libs
│   ├── logs                       # 日志目录，需要自己手动创建
│   ├── static                     # 静态文件目录，需要自己手动创建
│   ├── logging.ini                # django日志配置
│   ├── manage.py
│   ├── media
│   ├── requirements.txt           # django依赖包
│   └── yasql
└── yasql-fe                       # 前端代码目录
    ├── babel.config.js
    ├── config
    ├── dist                       # 已编译发布的代码，Nginx指定的目录
    ├── docs
    ├── jest.config.js
    ├── jsconfig.json
    ├── LICENSE
    ├── package.json
    ├── postcss.config.js
    ├── public
    ├── README.md
    ├── README.zh-CN.md
    ├── src
    ├── tests
    ├── vue.config.js
    └── yarn.lock
```