# HX.Matching UAT 发布（简版）

知识只写 SimpX。密钥/连接串在 AgileConfig，本文不写密文。

## 配置：基本不用动

- 业务仓各宿主 `appsettings.json` **不用改**。里面只有 AgileConfig 入口（`appId` / `nodes` / 默认 `env`），库、Redis、MQ、ES、多租户等都在配置中心。
- UAT 进程读配置中心的 **UAT** 环境即可。AgileConfig 里 UAT 已经配好、连的是 UAT 资源 → **发版不必再改一堆配置项**。
- 例外才动手：新开多租户开关、换库、换域名、容器 `INSTANCE_WORK_ID` 冲突、误开了 `DevHostOverride`（会盖住所有 Host）。

AdminV1 与 AdminV2 是两个 appId，别改串。

## 发什么

| 宿主 | 怎么上 UAT |
| --- | --- |
| AdminV1 / MerchantAdmin / MerchantApi / PartnerApi / Quartz | Jenkins `deploy/jenkins/Jenkinsfile.orchestrator` → 推各部署仓 **`uat`** |
| **AdminV2** | **不在** orchestrator；`jenkins-fast-deploy.sh` 或运维单独发 |

源码仓：`HX.MatchingApi`（流水线常见检出 `master` 或约定发版分支）。  
**不要**在 UAT 没验完时跑 `Jenkinsfile.promote`（那是 `uat`→`master` 生产）。

## 步骤（按顺序）

1. **确认分支**已合入要发的内容；本轮要不要 AdminV2。
2. **库脚本**（有增量才跑；先备份）  
   - 公共库：`public_baseline` → `public_seed`（已含 v2 菜单全量+角色授权）→ 本轮 public 增量  
   - 租户库：新库用 baseline+seed；存量用 `tenant_deploy`（**勿**对公共库跑）  
   - 总后台域名须先在 `hx_domain_binding` 首绑；需要时再对 `Job_V2_sys_tasks`  
3. **Jenkins orchestrator** 推五仓 `uat`；AdminV2 走单独通道。
4. **拉起/滚动**进程（建议先 Quartz，再开放口，再后台）。
5. **冒烟**（最短）  
   - 各宿主 `GET /version` 对上当次构建  
   - 总后台域名能登录（AdminV2）  
   - 带租户调一条业务接口正常  
   - Quartz 分租户 Job 无 `ConfigId was not found t_Txxxx`
6. **记下**构建号 / 版本 / 跑过的 SQL；不过就修，别 promote。

## 回滚

- 代码：部署仓 `uat` 回上一提交（或上一镜像）再拉起。  
- 库：对应 rollback / 备份还原；先停 Job。  
- 配置（仅当真改过 AgileConfig）：配置中心回滚后重启进程。

## 分工

`@@DEVOPS` 环境与部署 · `@@QA` 业务验收 · `@@TL` 看证据放行。
