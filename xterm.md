# xterm

xterm使用xterm.js和paramiko实现的交互式shell功能，支持实时的输入和输出


**配置**

1. 登陆后台：`http://sqlaudit.example.com/admin`，用户名：admin，密码：1234.com

2. 依次选择：`WEBSHELL` --> `Webshell` --> `增加 webshell` ，根据自己的需求进行修改或增加

3. 最后，需要打开sshd服务，`service sshd start`

**例如绑定redis**

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/admin/db_config_4.png)

同理，也可以绑定其他的，如：mongodb，`mongo --host 192.168.0.52 -port 27017`


**授权使用**

然后管理员用户登录后台，在`用户`，进入指定的用户详情，对用户进行绑定授权即可，该用户登录前台即可使用