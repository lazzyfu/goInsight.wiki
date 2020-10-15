* [设置会话过期时间](#设置会话过期时间)
* [修改admin密码](#修改admin密码)

## 设置会话过期时间
编辑文件：yasql/yasql/settings.py
```python
JWT_AUTH = {
    # 设置token过期时间为12小时
    'JWT_EXPIRATION_DELTA': datetime.timedelta(seconds=12 * 60 * 60),
    'JWT_AUTH_HEADER_PREFIX': 'JWT',
    'JWT_ALLOW_REFRESH': True,
    'JWT_SECRET_KEY': None,
    'JWT_GET_USER_SECRET_KEY': 'users.utils.jwt_get_user_secret',  # 为每个用户动态生成加密key
    'JWT_REFRESH_EXPIRATION_DELTA': datetime.timedelta(days=1),
}
```

修改：JWT_EXPIRATION_DELTA部分，然后重启服务(supervisorctl restart yasql-server)

## 修改admin密码
1. 登录后台http://xxx.xxx.xxx/admin
2. 输入系统默认的账号密码：admin / 1234.com
3. 依次选择：用户表 -> admin -> 密码 ，输入框填入明文密码，点击保存即可，系统会自动获取明文密码进行加密

