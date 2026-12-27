# M 站后续需求跟进清单

2026 年 12 月 28 日凌晨（北京时间）复核，条目与 12 月 26 日一致。Lark 决策表共有 145 条有标题的需求。129 项纳入后续跟进，14 项已有对应 Jira，2 项为合并或不做记录。

## P0 重点跟进

P0 最新为 41 项，Lark 排期 0–4 分别为 5、18、11、6、1 项。 29 项列为后续跟进，12 项已有对应 Jira。

| Lark 排期顺序 | 后续跟进 | 已有对应 Jira | 合计 |
| --- | --- | --- | --- |
| 0 | 1 | 4 | 5 |
| 1 | 12 | 6 | 18 |
| 2 | 11 | 0 | 11 |
| 3 | 5 | 1 | 6 |
| 4 | 0 | 1 | 1 |

- 顺序 0 的 5 项为 AI 超级交易员跟单、AI 基金入口、资产分期解锁、代理商分代交易明细权限、理财 H5 返回优化。AI 超级交易员 App 前端已进入开发。
- 其它档位和项目节点可从 [Lark 决策表](https://fjpz154g3uwc.jp.larksuite.com/wiki/HUSywYo2ViPNsdkY88Jj8V97p9n?table=tblSUL9DSrRK9Ory&view=vewGJnQcDB) 与 [产品需求任务清单](产品需求任务清单_2026-12-28.md) 查看。

### 排期 0 专项跟进

12 月 28 日凌晨复核。排期 0 共 5 项，4 项已匹配 Jira，3 项的研发工单处于「需求开发中」。本轮未见这五项进入提测的记录。 [Lark 排期视图](https://fjpz154g3uwc.jp.larksuite.com/wiki/HUSywYo2ViPNsdkY88Jj8V97p9n?table=tblSUL9DSrRK9Ory&view=vewojNfm38)

| 事项 | PM | Jira 最新状态 | 网页版 Lark 已确认 | 下一节点 |
| --- | --- | --- | --- | --- |
| 资产分期解锁（币、股票资产） | 嘟嘟 | [项目 Epic](https://pm.ethbtc01.com/browse/MILLION-8345)为「无」，经办人未分配。[平台币相关单](https://pm.ethbtc01.com/browse/MILLION-8160)也为「无」。 | 12 月 23 日产品中心明确复用打新、活动平台。空投代币进入现货账户，股票进入股票账户。[打新按月解锁 PRD](https://fjpz154g3uwc.jp.larksuite.com/wiki/PRMswS88siFodmk6MiyjhZICpuf) · [新年空投 PRD](https://fjpz154g3uwc.jp.larksuite.com/wiki/FegawAQ0GicRuekeVkqj5k0epXc) | 嘟嘟确认首期账户、待释放池、研发和 QA 分工及排期。 |
| 代理商分代新增查看交易明细权限等 | 嘟嘟 | [后端｜云锦](https://pm.ethbtc01.com/browse/MILLION-8699)开发中。[前端｜泽凯](https://pm.ethbtc01.com/browse/MILLION-8700)、[测试｜顾远舟](https://pm.ethbtc01.com/browse/MILLION-8701)均为「无」。父单 [MILLION-6258](https://pm.ethbtc01.com/browse/MILLION-6258)。 | 集团模式方案已明确，分代可看伞下数据，只能修改直属下级。后台权限开关默认关闭。[代理商分代权限 PRD](https://fjpz154g3uwc.jp.larksuite.com/wiki/RnNnwBHAWiYIa3kpd9kjvIAlp5g) | 嘟嘟确认后端联调日期，收齐前端接单、权限用例和提测节点。 |
| 理财 H5 返回逻辑优化：保留 App 来源页面 | 嘟嘟 | [前端｜简行](https://pm.ethbtc01.com/browse/MILLION-8596)为「需求开发中」，12 月 26 日更新。客户端单与 QA 节点待核。 | PRD 要求从 App 进入 H5 后返回来源页，页面返回、系统返回和已支持侧滑行为一致。[理财 H5 返回 PRD](https://fjpz154g3uwc.jp.larksuite.com/wiki/CjdpwpyNUiVGGlkthiCjxmflpky) | 嘟嘟与简行确认 App 容器是否需要配套改动，再定 iOS、Android 回归和提测。 |
| AI 超级交易员跟单 | 子良 | [项目 Epic](https://pm.ethbtc01.com/browse/MILLION-8466)已建，[App 前端｜莱德](https://pm.ethbtc01.com/browse/MILLION-8467)自 12 月 25 日为「需求开发中」。Epic 下当前仅见该开发单。 | 12 月 22 日已评审，12 月 25 日在项目沟通中同步设计稿。[AI 跟单与 AI 基金 PRD V0.49](https://fjpz154g3uwc.jp.larksuite.com/wiki/S9PowMZNyi05h3kUuWljIvylpQe) | 子良与莱德核对新版 PRD，确认后端、QA 承接及首轮联调日期。 |
| 跟单首页 AI 基金入口 | 子良 | 本轮 Jira 搜索未匹配独立交付单。 | 12 月 22 日已评审，12 月 24–25 日同步设计。莱德 12 月 26 日在 Lark 打卡列入当天工作计划。App 入口复用理财 AI 分类，纳入列表、详情和历史净值。[AI 跟单与 AI 基金 PRD V0.49](https://fjpz154g3uwc.jp.larksuite.com/wiki/S9PowMZNyi05h3kUuWljIvylpQe) | 子良确认 App 与净值服务的分工、独立工单及提测日期。 |
