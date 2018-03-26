部署/升级
===============

### 部署（两种部署方式，任选一种即可）
#### 方式一：源码部署文档（不推荐）
_[手动部署 install.txt <点击查看>](https://github.com/lazzyfu/AuditSQL/blob/master/media/files/install.txt)_

#### 方式二：Docker部署（已封装成docker镜像，执行拉取，启动服务即可）
首先需要安装docker服务，官网：https://www.docker.com/ 请下载对应平台的版本进行安装，了解

step1：拉取docker镜像
```bash
docker pull lazzyfu/auditsql
```

step2：启动docker容器
```bash
docker images
docker run -itd -p 80:8000 --name=auditsql 459ad0efb89d /bin/bash
docker ps -a
docker exec -it 2d91d72dd15f /bin/bash
```

step3：修改域名

vim /etc/nginx/conf.d/nginx.conf
```bash
# 改成自己的域名
# 需要做域名解析或者自己本地hosts文件绑定宿主机IP
server_name auditsql.example.com;
```