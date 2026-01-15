
# 目录

- [目录](#目录)
- [内容](#内容)
  - [Online DDL](#online-ddl)
  - [如何利用ALGORITHM=INSTANT特性？](#如何利用algorithminstant特性)
  - [我应该怎样使用该特性？](#我应该怎样使用该特性)

# 内容

## Online DDL

goinsight为了**避免MySQL改表DDL导致服务不可用**，会自动使用`gh-ost`工具封装DDL语句进行执行。

## 如何利用ALGORITHM=INSTANT特性？
>
> 可以降低大表改表的成本

当前`go-ost`工具在[GA release v1.1.6](https://github.com/github/gh-ost/releases/tag/v1.1.6)发行版已经支持了MySQL8.0 ONLINE DDL功能。

如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/eee14c2e-1355-4b3e-b887-cb7bc756b199)

原理是`gh-ost`先执行`ALTER /* gh-ost */ TABLE %s.%s %s, ALGORITHM=INSTANT`
- 执行成功，直接返回
- 执行失败，接着继续按照原方式执行操作

<img width="831" alt="image" src="https://github.com/lazzyfu/goInsight/assets/14190782/7c351b05-a63a-4f2f-82ef-c665db878ea8">

## 我应该怎样使用该特性？

现在您可以在`config.yaml`配置文件指定参数`--attempt-instant-ddl`来实现。配置如下图：

![image](https://github.com/lazzyfu/goInsight/assets/14190782/ad5257ff-d605-4a16-b1fe-d2f5ee0e697b)

最后，记得重启goinsight服务。
