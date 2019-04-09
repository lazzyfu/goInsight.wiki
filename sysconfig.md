系统配置依赖的配置文件：/data/web/opsql/config/config.py


## 启用邮件通知
用于发送工单流程通知，包括：提交、审批、执行、复核、关闭、回复等工单通知邮件

```python
# 邮箱配置
# 使用有效发送消息推送，可以和钉钉一起使用或单独使用
EMAIL = {
    'enable': True,
    'email_host': 'smtp.exmail.qq.com',
    'email_port': 465,
    'email_host_user': 'xxx@xxx.com',
    'email_host_password': '123.com',
    'email_use_ssl': True
}
```

更改为自己的邮箱，然后重启uwsgi服务。supervisorctl restart uwsgi

## 启用钉钉通知
和邮件的作用一样，仅支持钉钉机器人，可在群组里面@联系人(如果该联系人的手机号正确的话)
```python
# 钉钉通知
# 使用钉钉发送消息推送，可以和邮件一起使用或单独使用
DINGDING = {
    'enable': True,
    'webhook': "https://oapi.dingtalk.com/robot/send?access_token=74fc2cb89dea792"
               "ad276b336dec5e9fed0ee7484791abba93c65f68fxxxx"
}
```

## 启用域名提示
用于邮件或钉钉通知中的域名显示

```python
# 域名配置
# 用于邮件里面的提示
DOMAIN_NAME = {
    'value': 'http://127.0.0.1:8000'
}
```
