> [!TIP]
> 项目截图预览，如无法查看，请科学上网~

## 用户管理界面
功能：新建用户/编辑/删除/搜索用户

![image](https://github.com/lazzyfu/goInsight/assets/14190782/b282f4e2-bb9c-4eb3-8773-91fd06565c93)

## 角色管理界面
功能：管理用户角色

![image](https://github.com/lazzyfu/goInsight/assets/14190782/df2fd766-3304-4df8-93ff-10b7c6fe6e91)



## 组织管理界面
功能：组织管理，支持自定义任意层级的组织，支持用户绑定到组织。

![image](https://github.com/lazzyfu/goInsight/assets/14190782/b475cf12-a5b0-4d1f-a5a5-e58bf91b8306)
![image](https://github.com/lazzyfu/goInsight/assets/14190782/77c7c51b-d27d-4904-8e7c-9a43a4f74302)

## 用户登录
功能：用户登录、绑定2FA认证

<img width="621" alt="image" src="https://github.com/lazzyfu/goInsight/assets/14190782/99cab247-29ba-4064-9c77-f621d92af940">

![2fa](https://github.com/lazzyfu/goInsight/assets/14190782/601374df-5b08-4c17-b12f-64e1096f13c3)
![2fa_bind](https://github.com/lazzyfu/goInsight/assets/14190782/2dbfa8c3-c5c0-49ea-833b-8a977454de6c)
![2fa_verify](https://github.com/lazzyfu/goInsight/assets/14190782/9ca2359c-eed5-48de-8482-1546ad4f9c5c)
![user](https://github.com/lazzyfu/goInsight/assets/14190782/fcf3d4e0-b34e-4a99-9bc4-b85dabb15f26)

## 数据查询
功能：提供给研发、测试等人员数据库表数据查询权限

![das](https://github.com/lazzyfu/goInsight/assets/14190782/6434947a-afe6-4187-acff-1e34f84f1351)

## 工单
功能：提交DML/DDL工单、审批、复核、执行工单等

![dml](https://github.com/lazzyfu/goInsight/assets/14190782/18c45de5-032b-4d3d-83d8-8618e3d84a89)
![ddl](https://github.com/lazzyfu/goInsight/assets/14190782/cc7ac504-8e7c-4f50-b8b3-9602c7f49dd1)
![orders](https://github.com/lazzyfu/goInsight/assets/14190782/bf92b284-4f5b-4e09-8966-89861a061c52)

支持SQL内容部分关键字高亮，起到提醒的作用，如UPDTAE、UNIQUE等关键字。

![order_detail](https://github.com/lazzyfu/goInsight/assets/14190782/67e81c79-4874-4577-9029-d7d572ac8464)

支持实时输出执行进度，如gh-ost，show processlist等。

![image](https://github.com/lazzyfu/goInsight/assets/14190782/29d99774-f8e4-45fd-98a9-7ab12abdc674)

## DML语句生成的回滚SQL
功能：目前仅支持对MySQL DML语句生成回滚SQL，通过解析binlog原理实现。

![image](https://github.com/lazzyfu/goInsight/assets/14190782/77bdd76e-2897-4301-81e1-4986f5543037)

## 使用Hook
功能：支持快速将工单hook到其他环境，避免重复提交工单

![image](https://github.com/lazzyfu/goInsight/assets/14190782/7088a26a-5283-418a-8e47-a9e3584d8213)


## 消息
功能：推送工单消息

![msg_commit](https://github.com/lazzyfu/goInsight/assets/14190782/c15f5518-6f15-4620-9d32-d06a74df7a82)
![msg_audit](https://github.com/lazzyfu/goInsight/assets/14190782/ed832fd8-4be9-464d-83b6-fbf7cb2de486)
