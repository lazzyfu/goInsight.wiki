goinsight会自动使用`gh-ost`工具封装MySQL DDL语句进行执行。

当前`go-ost`工具在[GA release v1.1.6](https://github.com/github/gh-ost/releases/tag/v1.1.6)发行版已经支持了MySQL8.0 ONLINE DDL功能。

如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/eee14c2e-1355-4b3e-b887-cb7bc756b199)

现在您可以在`config.yaml`配置文件指定参数`--attempt-instant-ddl`来实现。配置如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/ad5257ff-d605-4a16-b1fe-d2f5ee0e697b)

最后，记得重启goinsight服务。