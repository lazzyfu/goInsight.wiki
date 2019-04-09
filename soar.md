## 小米SOAR配置

本系统采用的是soar提到的『生产环境』和『测试环境』的结构

生产环境：

页面左侧选择的『环境和库名』均被认为是生产环境，只需要select权限即可

下面settings.py文件里面配置的是『测试环境』

由于soar会检测每个环境的数据库版本，因此，需要『测试环境』的数据库版本大于『生产环境』的版本

**下载soar**
```bash
cd /usr/local/bin
wget https://github.com/XiaoMi/soar/releases/download/0.9.0/soar.linux-amd64 -O soar
chmod a+x soar

```

**编辑配置文件**
vim /data/web/opsql/config/config.py

```python
# SOAR测试数据库
SOAR_CONFIG = {
    # testenv需要指定
    # 该用户作为测试环境，需要all privileges权限
    # 请确保配置的测试环境数据库的版本大于生产环境的数据库版本
    "testenv": {
        "SOAR_HOST": "127.0.0.1",
        "SOAR_PORT": 3306,
        "SOAR_USER": "root",
        "SOAR_PASSWORD": "123.com"
    },
    "arguments": [
        # 额外的SOAR参数在下面逐行添加即可
        "-allow-online-as-test=false",  # 此参数不要修改，使用的是SOAR推荐的生产环境和测试环境的架构
        "-report-type=markdown",  # 此参数不要修改，前台对markdown格式进行了转码
        "-drop-test-temporary",
        "-max-join-table-count=5",
        "-max-group-by-cols-count=5",
        "-max-distinct-count=5",
        "-max-index-cols-count=5",
        "-only-syntax-check=false",
        "-allow-drop-index=false",
        "-explain=true",
        "-log-output=/tmp/soar.log"
    ]
}
```

最后记得重启下uwsgi服务哦