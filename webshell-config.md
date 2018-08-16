webshell配置
***

webshell目的是提供给mongodb和redis的查询使用，就是一个term终端。是通过xterm.js结合paramiko来实现的交互式，类似于xshell。同时实现了授权访问

```python
vim settings.py

# webshell主机，使用本机地址即可
WEBSHELL_HOST = '127.0.0.1'
WEBSHELL_PORT = 22
WEBSHELL_USER = 'webshell'
WEBSHELL_PASSWORD = 'webshell123.com'
```

```bash
# 创建用户
ln -s /bin/bash /bin/rbash
useradd webshell -s /bin/rbash
echo 'webshell123.com' | passwd --stdin webshell
echo 'export PATH=$HOME/bin' >> /home/webshell/.bash_profile 
mkdir /home/webshell/bin

# 没有下面的命令，请自行安装包即可
ln -s /usr/bin/mongo /home/webshell/bin/mongo
ln -s /usr/bin/redis-cli /home/webshell/bin/redis-cli
```

后台配置

![](https://github.com/lazzyfu/AuditSQL/blob/master/media/png/webshell-config.png)

最后绑定给用户：
在后台->账户配置->账户,打开需要授权的用户，有个：WEBSHELL授权，选择，保存即可