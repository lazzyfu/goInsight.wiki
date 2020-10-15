## 克隆项目

在部署之前需要先获取项目代码

命令如下：

```bash
mkdir /data/www
git clone https://github.com/lazzyfu/YaSQL.git yasql
```

## 目录结构说明
```bash
➜ tree yaSQL -L 2
yaSQL                              # 根目录
├── LICENSE
├── README.md
├── example_pic
│   ├── commit.png
│   ├── detail.png
│   ├── execute.png
│   ├── execute_detail.png
│   ├── execute_result.png
│   ├── list.png
│   ├── msg_audit.png
│   ├── msg_commit.png
│   ├── msg_execute.png
│   └── msg_finish.png
├── yasql                          # 后端代码目录
│   ├── __init__.py
│   ├── __pycache__
│   ├── apps
│   ├── config.py
│   ├── libs
│   ├── logging.ini
│   ├── logs
│   ├── manage.py
│   ├── media
│   ├── requirements.txt
│   ├── static
│   ├── tt.md
│   ├── venv
│   └── yasql
└── yasql-fe                       # 前端代码目录
    ├── LICENSE
    ├── README.md
    ├── README.zh-CN.md
    ├── babel.config.js
    ├── config
    ├── dist                       # 线上nginx指定的目录，已编译完成的文件目录
    ├── docs
    ├── jest.config.js
    ├── jsconfig.json
    ├── package.json
    ├── postcss.config.js
    ├── public
    ├── src
    ├── tests
    ├── vue.config.js
    └── yarn.lock
```