# M 站 CFD 项目跟进台账

建档日期 2026-11-09。初始记录来自「CFD需求管理池」的「①需求池（关联项目）」工作表第 2–36 行。需求池的导出日期未确认，以下状态均为表内记录。

## 现货杠杆进度

核对时间为 **2026 年 12 月 28 日凌晨（北京时间）**。通过 Jira 网页复核 40 张重点工单，另核对 M 站及 E 站自 12 月 26 日 09:50 起更新的 60 张工单，并结合网页版 Lark 项目群确认业务口径。 [客户端测试](https://pm.ethbtc01.com/browse/MILLION-7131)和 [后端](https://pm.ethbtc01.com/browse/MILLION-7130)均为「QA测试中」，[PC 接续单](https://pm.ethbtc01.com/browse/MILLION-8243)仍在开发。H5 提额入口缺陷 [MILLION-8817](https://pm.ethbtc01.com/browse/MILLION-8817) 已关闭。12 月 26 日子良确认强平后小额留债与重复触发口径。

| 环节 | 当前状态 | 下一步 |
| --- | --- | --- |
| 后端 | [MILLION-7130](https://pm.ethbtc01.com/browse/MILLION-7130)「QA测试中」。12 月 26 日已确认强平尾差规则。平仓后账户净资产为正，剩余资产不足最小交易额时按正常留债处理。符合风险恢复条件后结束强平接管。再次触发时若无可处置资产，持续监控，不重复发起强平或收取强平费。 | 云锦与测试核对强平后的正常留债及错误码。 |
| Web／PC／H5 | [PC 接续单](https://pm.ethbtc01.com/browse/MILLION-8243)由火绒经办，仍在开发。[H5 提额入口缺陷](https://pm.ethbtc01.com/browse/MILLION-8817)已关闭。 | 核对 PC 交包日及 H5 回归。 |
| App | 12 月 25 日已发 iOS、Android 新测试包，可与 H5 同步设计走查。 | 文曦、雪月确认新包覆盖并复测划转、委托和借还款。 |
| 测试 | [客户端测试](https://pm.ethbtc01.com/browse/MILLION-7131)「QA测试中」。[iOS 计划委托缺陷](https://pm.ethbtc01.com/browse/MILLION-8350)已关闭。 | 文曦、雪月补测强平结束、正常留债、再次触及强平线三类边界。火绒确认 PC 交包日，云锦与 QA 对齐错误码。 |

| 待办 | 需要交付的结果 |
| --- | --- |
| 对齐 6 组 UI | 子良和设计逐项核稿。覆盖保证金弹窗、市价滑点、杠杆调整、个人预警、全仓／逐仓资产页及 PC 一键还款入口。 |
| 盈亏分析总览 | 主 PRD 已补资产字段取数。子良继续确认总览纳入杠杆数据的统计及展示。 [盈亏分析](https://fjpz154g3uwc.jp.larksuite.com/wiki/DHpCwUKWvi39cNkQyZOjIbYypnc) |
| 用例和接口口径 | 文曦、雪月按新版补用例，云锦确认全仓平仓后的预估 MMR 折算。 |
| 一键还款 | PC 入口已写入 PRD，为现货杠杆交易页「全仓 → 资产」。执行结束返回交易页并刷新。PC 设计和联调结果待确认。 |
| 单向持仓与历史记录 | 执行稿补了反向委托、在途委托及平仓自动还款的验收例。历史记录原型已同步设计沟通。子良和设计、云锦、文曦确认字段取数、设计走查及首批用例。 |

新版已补穿仓和基金代偿、强平费用、VIP 折扣及服务费、个人预警档位、资产字段和还款尾差。全仓、逐仓市价单按后端固定 2% 滑点保护更新。联调和回归按产品、设计和接口对齐后的口径检查。 [现货杠杆主 PRD](https://fjpz154g3uwc.jp.larksuite.com/wiki/Hnu9w0hsviDZHakDz0pjoclLp1e)

## 当前跟进重点

| 顺序 | 事项 | 最新已知状态 | 下一次要确认的事 |
| --- | --- | --- | --- |
| 1 | 风控运营后台（M1.4，7 项 P0） | 12 月 21 日清月将 [MILLION-8214](https://pm.ethbtc01.com/browse/MILLION-8214) 更新为「测试通过」。 | 子良和清月确认产品验收、缺陷关闭记录和发布计划。 |
| 2 | 股票两融｜平台经营数据后台 | 画师在财务群已确认整理需求，提交技术时间待核。 | 核对财务导出、手续费流水与首期交付范围。 [需求池单](https://pm.ethbtc01.com/browse/TEST-50) |
| 3 | 股票现金独立拆分 | 11 月 25 日新增跟进，按股票账户现金独立拆分理解，具体范围待确认。 | 确认现金账户及余额展示、划转、交易可用资金、两融与财务报表的影响，以及负责人和排期。 |
| 4 | 股票拆股／合股支持 | 11 月 25 日新增跟进，需求范围及交付状态待确认。 | 确认公司行动处理、持仓数量与成本调整、零碎股、在途订单及两融负债适配，以及负责人和排期。 |
| 5 | E 站 CFD 历史财务流水 | E 站历史流水待补，待同步后复核。 | 包子确认同步与补数批次，财务核对补账结果。 [CFD 财务对接群](https://fjpz154g3uwc.jp.larksuite.com/next/messenger/) |
| 6 | CFD 财务日志记账币种与余额记录优化 | 清月 12 月 23 日在 CFD 开发群确认 M 站测试环境就绪，请子良验收。[MILLION-8261](https://pm.ethbtc01.com/browse/MILLION-8261) 仍为「需求开发中」。 | 子良安排币种、余额和历史流水验收，清月回填结果。 |
| 7 | E 站同步 M 站 CFD 代码 | 火绒的前端单 [EAGLEX-800](https://pm.ethbtc01.com/browse/EAGLEX-800) 已转「待测试」，QA 单 [EAGLEX-801](https://pm.ethbtc01.com/browse/EAGLEX-801) 已进入「测试中」。 | 子良和清月确认覆盖范围、回归与发布计划，包子同步历史流水补数。 |
| 8 | 福利单门槛逻辑补充 | [QA 单](https://pm.ethbtc01.com/browse/MILLION-8456)「测试通过」，[开发单](https://pm.ethbtc01.com/browse/MILLION-8416)「待测试」。 | 子良与溪霏、文曦核对批次、PX 同步及上线回归。 |
| 9 | 福利单阶梯发放与盈利结算 | 福利单群已同步阶梯发放评审结论，明确熊一负责测试。[MILLION-8673](https://pm.ethbtc01.com/browse/MILLION-8673) 为「无」，沿用上次核实的泽凯和 High 优先级。[福利单阶梯发放与盈利结算 PRD V2.11](https://fjpz154g3uwc.jp.larksuite.com/wiki/TjZBwirHsi1Pw0kY3hDjAjO4pxf) | 子良将评审结论回填 PRD，与泽凯、溪霏和熊一确认研发排期、测试单及首轮用例。 |

本台账归集 15 项 CFD 进行中需求，包括 P0 7 项、P1 5 项、P2 3 项。子良已在开发群请清月跟进走查中的 P0、P1 项，逐项修复结果待确认。 [走查表](https://fjpz154g3uwc.jp.larksuite.com/wiki/O0hGwkeWGiwpsQkPZhdjrSByp2k)

## 已完成事项

| 确认日期 | 事项 | 完成范围 | 依据 |
| --- | --- | --- | --- |
| 2026-12-17 核实 | CFD 福利单按手数累计与首笔盈利解锁 | 福利单按手数累计及首笔盈利解锁已发布，溪霏在福利单群确认已发生产。Jira 测试通过，PX 同步和生产复核待确认。 | [测试单](https://pm.ethbtc01.com/browse/MILLION-8209) · [福利单群](https://fjpz154g3uwc.jp.larksuite.com/next/messenger/) |
| 2026-12-10 | CFD 福利单美分账户适配 | 美分账户适配。 [测试单 MILLION-8074](https://pm.ethbtc01.com/browse/MILLION-8074) | 用户确认已完成 |
| 2026-12-10 | CFD 佣金返佣与多账户财务对账 | 佣金返佣、BI 报表及多账户财务对账。 [对账需求池单 TEST-22](https://pm.ethbtc01.com/browse/TEST-22) | 用户确认已完成 |
| 2026-12-10 | CFD Lark 告警 | 连接状态、行情延迟、行情异常、交易失败、资金异常、开户异常，共 6 项。 | 用户确认已完成 |
| 2026-12-10 | CFD 账户与资金 | 多用户支持、美分净值汇总到总资产、负余额补零、新版资金划转验证。 [划转测试单 MILLION-6809](https://pm.ethbtc01.com/browse/MILLION-6809) | 用户确认已完成 |

## 其它事项（每日重点跟进）

11 月 30 日新增。每次日报和进度更新均需跟进本板块，记录提出时间、负责人、当日进展、卡点和下一步。

| 事项 | 提出时间 | 负责人 | 当前状态 | 下一步 | 最近更新 |
| --- | --- | --- | --- | --- | --- |
| 现货杠杆修改字体样式 | 2026-11-30 | 林风 | 已修复 | 验收结果待确认 | 2026-12-03 |
| 现货拖动条热区 | 2026-11-30 | 林风 | 已修复 | 交互回归结果待确认 | 2026-12-03 |
| 现货下单选择 100% 时无法下单 | 2026-11-30 | 林风 | 已修复 | 100% 下单回归结果待确认 | 2026-12-03 |

12 月 3 日产品确认林风负责的三项均已修复。12 月 9 日复核，三项验收及回归结果待确认。

## CFD 进行中需求池

12 月 9 日核对的 Lark「进行中需求」视图为 23 项。其中 1 项 P1 已转入独立跟单模块。12 月 10 日确认 6 项告警及 1 项负余额补零已完成，本台账当前归集 15 项。 [原需求池](https://fjpz154g3uwc.jp.larksuite.com/wiki/DD9RweXuqiftSpksr5gjW5FIpxe?table=tblMKR5iBkhSLFTA&view=vewL6TrEga) · 跟单 Tab

| 版本 | 优先级 | 当前需求 | 项数 |
| --- | --- | --- | --- |
| M1.4 | P0 | CFD 客户交易风险总览、B-Book 风险总览、客户基础信息查询、客户交易查询、客户经营总览、交易经营总览、CFD 经营总览 | 7 |
| 未填写 | P1 | CFD 客户转化路径、客户生命周期转化报表、核心链路完成生产级压测、数据定期备份、用户 VIP 等级影响 CFD 权益 | 5 |
| 未填写 | P2 | 互抵平仓、停损挂单、CFD K 线持仓与挂单标签展示 | 3 |

互抵平仓主需求仍列在 Lark 进行中视图，返佣兼容子项已上线。M 站多账户和资金划转记录见「已完成事项」。

## 进展记录

**2026-12-28 凌晨**　清月 12 月 23 日在 CFD 开发群确认 M 站测试环境就绪，请子良验收。[MILLION-8261](https://pm.ethbtc01.com/browse/MILLION-8261) 仍为「需求开发中」。 福利单群已同步阶梯发放评审结论，明确熊一负责测试。[MILLION-8673](https://pm.ethbtc01.com/browse/MILLION-8673) 为「无」，沿用上次核实的泽凯和 High 优先级。[福利单阶梯发放与盈利结算 PRD V2.11](https://fjpz154g3uwc.jp.larksuite.com/wiki/TjZBwirHsi1Pw0kY3hDjAjO4pxf) 评审确认报名按同一 UID 下 CFD 账户合计余额定档，发放时再按参与账户当期资金校验对应档位。

**2026-12-26 上午**　12 月 21 日清月将 [MILLION-8214](https://pm.ethbtc01.com/browse/MILLION-8214) 更新为「测试通过」。 火绒的前端单 [EAGLEX-800](https://pm.ethbtc01.com/browse/EAGLEX-800) 已转「待测试」，QA 单 [EAGLEX-801](https://pm.ethbtc01.com/browse/EAGLEX-801) 已进入「测试中」。 12 月 25 日文曦完成回归，[MILLION-8456](https://pm.ethbtc01.com/browse/MILLION-8456) 转「测试通过」。 已核对 [MILLION-8673](https://pm.ethbtc01.com/browse/MILLION-8673) 的 Jira 优先级为 High，经办人为泽凯。


**2026-12-21 上午**　现货杠杆 App 继续测试，PC 接续单进入「需求开发中」，交包日待确认。CFD 财务日志优化已部署 M 站测试环境，等待 QA 回归。E 站同步 M 站 CFD 代码已拆分为 4 张研发单和 1 张 QA 单。CFD 风控后台可先组织产品验收，仍有 2 个问题待修复或验证。 [网页版 Lark](https://fjpz154g3uwc.jp.larksuite.com/next/messenger/)

**2026-12-17 下午**　平台风险总览测试中，页面当前直接列出 5 张关联缺陷，3 张已关闭、2 张已解决待验证。清月复测经营指标缺项与标准账户持仓精度。 [MILLION-8298](https://pm.ethbtc01.com/browse/MILLION-8298) · [MILLION-8321](https://pm.ethbtc01.com/browse/MILLION-8321) 福利单按手数累计及首笔盈利解锁已发布，溪霏在福利单群确认已发生产。Jira 测试通过，PX 同步和生产复核待确认。 12 月 17 日，嘟嘟将新增 CFD 手数需求交给溪霏先看后端，前端待拉入。 [网页版 Lark](https://fjpz154g3uwc.jp.larksuite.com/next/messenger/)

**12 月 16 日上午**　CFD 福利单累计额度与解锁首笔盈利测试通过。现货杠杆全仓／逐仓平仓交互和全量接测范围继续核对。[福利单测试](https://pm.ethbtc01.com/browse/MILLION-8209) · [现货杠杆主单](https://pm.ethbtc01.com/browse/MILLION-7126)

| 更新日期 | 事项 | 已确认变化 | 负责人、下一步与时间 |
| --- | --- | --- | --- |
| 2026-11-09 | 初始建档 | 录入需求池基线 | 待项目进展更新 |
| 2026-11-09 | 多账户／美分账户 | [MILLION-7116](https://pm.ethbtc01.com/browse/MILLION-7116) 为「QA测试中」。70 个关联缺陷中，50 已关闭、6 已修复BUG但未关闭、4 处理中、10 BUG待修复。未关闭项按标题端别归类为 Web/H5 9、Android 6、iOS 4、API 1。 | QA 经办人清月。重点跟进 [Android 止盈止损校验](https://pm.ethbtc01.com/browse/MILLION-7284)、[API 首次转入耗时超 7 秒](https://pm.ethbtc01.com/browse/MILLION-7294)、[Web/H5 划转金额取值修复复验](https://pm.ethbtc01.com/browse/MILLION-7292)。各端通过结论与上线时间待确认。 |
| 2026-11-09 | 历史 K 线导入 | [MILLION-6346](https://pm.ethbtc01.com/browse/MILLION-6346) 被 [MILLION-7299](https://pm.ethbtc01.com/browse/MILLION-7299) 阻塞。多次滑动后历史 K 线加载失败，缺陷状态为「BUG待修复」。 | 缺陷经办人火绒，需求经办人包子。修复及复测日期待确认。 |
| 2026-11-09 | 2000 倍杠杆 | [黄金配置验证 MILLION-6914](https://pm.ethbtc01.com/browse/MILLION-6914) 的工作流状态为「任务完成」，「解决结果」仍显示「未解决」。 | 验证单经办人清月。具体测试结论、其他标的范围及上线时间待确认。 |
| 2026-11-09 | 持仓分享 | [H5 工单 MILLION-6334](https://pm.ethbtc01.com/browse/MILLION-6334) 和 [盈亏分享工单 MILLION-6337](https://pm.ethbtc01.com/browse/MILLION-6337) 均为「待测试」。第三张同名工单 MILLION-6335 无法打开。 | H5 工单经办人火绒，MILLION-6337 经办人北风。整体测试结论待确认。 |
| 2026-11-09 | V1.5 核对口径 | [MILLION 发布版本列表](https://pm.ethbtc01.com/projects/MILLION?selectedItem=com.atlassian.jira.jira-projects-plugin%3Arelease-page) 未显示 V1.5。按需求池名称匹配 Jira 工单，缺陷数字仅覆盖美分账户主测试单的直接关联项。交易展示改版、PCWEB 行情页面未匹配到可确认状态的 Jira 工单。 | 版本级 QA 通过率、放行结论和上线时间待确认。 |
| 2026-11-09 | Lark 需求池更新 | 原基线中的 3 项 M1.4 财务 P0 从「开发中」转为「已上线」。M1.4 的[已上线需求视图](https://fjpz154g3uwc.jp.larksuite.com/wiki/DD9RweXuqiftSpksr5gjW5FIpxe?table=tblMKR5iBkhSLFTA&view=vewOzcSLCx)同时列有「资金结算对账」，该项不在原进行中基线。其余 32 项的状态与原基线一致。 | 三项财务需求的日期字段为空，备注仍保留多账户依赖。实际投产日期及多账户适配范围待核实。M1.4 剩余 7 项风控运营需求仍依赖多账户，6 项告警备注仍为停滞。 |
| 2026-11-09 | CFD 开发群、CFD 修点 bug | 11 月 6 日，林风和北风确认推荐、搜索推荐走客户端映射，包子确认可用 .usc 后缀。清月反馈 App 未发起美分账户自选请求，Web 自选缺 CFD，火绒接手补充。划转先测新版功能，样式在划转优化侧测试，讨论时两个分支尚未合并。分享方面，H5 已隐藏收益率，产品同意 App 同步隐藏，后续随优化恢复。 | 确认各端自选回归、划转分支合并及同批发版安排。[划转优化](https://fjpz154g3uwc.jp.larksuite.com/wiki/PeXpw8kIfirBWVkFwDnjTPB0pob) |
| 2026-11-09 | CFD 开发群，历史 K 线 | 包子已在测试环境补数据并优化加载，子良回复会验收。 | 复测连续滑动加载，确认产品验收并核对 [MILLION-7299](https://pm.ethbtc01.com/browse/MILLION-7299)。 |
| 2026-11-09 | 福利单 CFD、CFD 开发群 | 福利单群此前确认后端已部署，福利单命中不参与代理商返佣。11 月 9 日开发群确认福利单仅走标准账户，林风提出链接带标准账户标识，随后表示先评估是否需要火绒改 H5 参数。 | 林风、北风和火绒确认实现，回归仅有美分账户及同时拥有双账户的场景。活动开关状态和跳转发布结果待确认。 |
| 2026-11-09 | 代理商优化 | 11 月 6 日，子良请云锦排 CFD 互抵平仓返佣识别规则开发。测试环境可用，子良说明生产入口先关闭，兼容上线后再打开。此前云锦反馈福利单排除返佣规则在测试环境完成。 | 云锦确认开发排期，闻人霄跟进回归，兼容上线后恢复生产入口。[互抵平仓返佣兼容](https://fjpz154g3uwc.jp.larksuite.com/wiki/BY5swXHeZiDaIHkn9fJjgEHqpIg) |
| 2026-11-09 | CFD 财务对接 | 群内最新可见消息为 9 月 16 日。历史口径为日结按 UTC+8，包子已把财务流水和对账表汇总发给尚宁，当时 BI 定期复制未做。 | 三项财务需求的最新状态仍取自需求池。群中未见投产日期或 BI 备份完成确认。[财务流水和对账表汇总](https://fjpz154g3uwc.jp.larksuite.com/wiki/LJRpwbokMi3ynGkk5ynjR1qvp9d) |
| 2026-11-09 | 多账户 Jira 复查 | [主测试单 MILLION-7116](https://pm.ethbtc01.com/browse/MILLION-7116) 仍为「QA测试中」，经办人清月，结束时间字段为 11 月 9 日。70 个直接关联缺陷中，58 已关闭、8 已修复但未关闭、3 处理中、1 待修复。未关闭项按端别归类为 Android 4、iOS 4、Web/H5 3、API 1。上次重点的 Android 止盈止损校验和 Web/H5 划转金额取值均已关闭。 | 包子的 [API 首次转入超 7 秒](https://pm.ethbtc01.com/browse/MILLION-7294) 待修复。林风处理 [Android 福利单跳转未提示开户](https://pm.ethbtc01.com/browse/MILLION-7289)、[未激活美分账户切换异常](https://pm.ethbtc01.com/browse/MILLION-7192) 和 [资产下拉重复](https://pm.ethbtc01.com/browse/MILLION-7166)。QA 放行结论与发版时间待确认。 |
| 2026-11-09 晚 | 多账户与福利单 | [主测试单](https://pm.ethbtc01.com/browse/MILLION-7116) 仍在 QA。74 个直接关联缺陷中，61 已关闭、4 已修复但未关闭、3 处理中、6 待修复。较上次新增关联 MILLION-7375 至 MILLION-7378，另有 [iOS 福利单跳转未提示开户](https://pm.ethbtc01.com/browse/MILLION-7288) 从「已修复BUG」回到「BUG待修复」。[首次转入超 7 秒](https://pm.ethbtc01.com/browse/MILLION-7294) 仍待修复。 | 清月确认必须修复项、复测及放行。福利单两端跳转回归和划转优化是否同批上线待确认。 |
| 2026-11-09 晚 | 历史 K 线与互抵平仓 | [历史 K 线加载缺陷](https://pm.ethbtc01.com/browse/MILLION-7299) 21:16 更新后仍待修复，经办人为包子。代理商优化群里云锦确认互抵平仓返佣兼容已发 M 站测试环境一版，并请闻人霄排测试。 | 历史 K 线等待验收结论。互抵平仓等待测试档期及样本成交，测试通过并上线后再恢复生产入口。[互抵平仓返佣兼容](https://fjpz154g3uwc.jp.larksuite.com/wiki/BY5swXHeZiDaIHkn9fJjgEHqpIg) |
| 2026-11-09 晚 | 测试环境划转 | 清月先在单聊反馈划转请求卡在「处理中」。开发群划转话题里，包子查到测试大账户关联不到用于划转的 USDT 钱包。补充资金后，清月 21:11、火绒 21:13 分别确认可划转。 | 钱包关联异常的原因及空余额场景回归待确认。此次恢复与 [首次转入超 7 秒](https://pm.ethbtc01.com/browse/MILLION-7294) 分开记录。新版划转是否与多账户同批发版待定。[划转优化](https://fjpz154g3uwc.jp.larksuite.com/wiki/PeXpw8kIfirBWVkFwDnjTPB0pob) |
| 2026-11-09 晚 | 历史 K 线数据覆盖 | 子良在清月单聊同步发现缺几个月历史数据，并请包子补齐。包子回复次日处理。 | 11 月 10 日跟进补齐的月份与样本，复验加载缺陷 [MILLION-7299](https://pm.ethbtc01.com/browse/MILLION-7299)。 |
| 2026-11-09 晚 | 返佣与 BI | 17:15 云锦在《CFD互抵平仓返佣兼容》评论确认互抵成交必须成对。产品功能同步群另有运营反馈无法设置 CFD 佣金，运营先排查上级是否有 CFD 配置，结果待回。CFD 数据报表群里，包子确认仅第七章新增，拟次日和尚宁对齐。 | 成对成交纳入返佣测试。佣金配置与互抵平仓分别跟进。11 月 10 日确认 BI 规则对齐结果。[互抵平仓返佣兼容](https://fjpz154g3uwc.jp.larksuite.com/wiki/BY5swXHeZiDaIHkn9fJjgEHqpIg) |
| 2026-11-09 晚 | 多账户 QA 与发版口径 | 复查 [主测试单](https://pm.ethbtc01.com/browse/MILLION-7116) 仍在 QA，74 个关联缺陷中 61 个已关闭。Android 图标和 2000X 文案、资产保留两位小数等已提 Jira。格鲁吉亚运营支持群讨论过部分产品提高到 2000 倍，测试完计划和美分账户一起上线，群里提到约两周，正式发版窗口未确认。 | 清月确认必修缺陷和各端回归结果，产品确认同批发版范围与日期。 |
| 2026-11-09 | 产品管理后台（M1.5，P2） | V1.0.2 新增买入／卖出库存费 Excel 导入。V1.0.3 从模板、预览和日志移除服务器字段，按 MT5 组别和品种代码定位。V1.0.4 明确由后端调用 MT5 Manager API 更新指定组内品种的库存费，回读一致后刷新本地快照。现有配置查询及「从 MT5 更新配置」仍是读取路径。 | 文档和离线原型已更新，开发、提测和上线节点待确认。联调重点验证组别能唯一定位、只改目标组内品种、回读不一致进入「待核对」。[产品管理后台](https://fjpz154g3uwc.jp.larksuite.com/wiki/YIzqw0USfishz7kOBFojVS80pTd) · [需求池版本视图](https://fjpz154g3uwc.jp.larksuite.com/wiki/DD9RweXuqiftSpksr5gjW5FIpxe?table=tblMKR5iBkhSLFTA&view=vewq6tq7u1) |
| 2026-11-10 | 多账户 Jira 复查 | [主测试单 MILLION-7116](https://pm.ethbtc01.com/browse/MILLION-7116) 仍为「QA测试中」。74 个直接关联工单中，61 已关闭、8 已修复但未关闭、2 处理中、3 待修复。较 11 月 9 日晚，[iOS 福利单跳转](https://pm.ethbtc01.com/browse/MILLION-7288)、[Android 福利单跳转](https://pm.ethbtc01.com/browse/MILLION-7289)、[Android 账户图标和 2000X 文案](https://pm.ethbtc01.com/browse/MILLION-7376)、[Android 命名调整](https://pm.ethbtc01.com/browse/MILLION-7378) 转为「已修复BUG」。 | 包子的 [首次转入超 7 秒](https://pm.ethbtc01.com/browse/MILLION-7294)、林风的 [Android 资产两位小数](https://pm.ethbtc01.com/browse/MILLION-7377) 及未分配的 [美分账户验证](https://pm.ethbtc01.com/browse/MILLION-7375) 待修复。林风的 [资产下拉重复](https://pm.ethbtc01.com/browse/MILLION-7166) 和 [未激活美分账户切换异常](https://pm.ethbtc01.com/browse/MILLION-7192) 处理中。清月确认复测和放行，主单结束时间仍为 11 月 9 日，发版时间待确认。 |
| 2026-11-10 | 历史 K 线、盈亏分享、2000 倍杠杆 | [历史 K 线故事单](https://pm.ethbtc01.com/browse/MILLION-6346) 仍关联阻塞缺陷 [MILLION-7299](https://pm.ethbtc01.com/browse/MILLION-7299)，缺陷为「BUG待修复」。[H5 盈亏分享](https://pm.ethbtc01.com/browse/MILLION-6334) 和 [盈亏分享](https://pm.ethbtc01.com/browse/MILLION-6337) 均为「待测试」。[2000 倍黄金配置验证](https://pm.ethbtc01.com/browse/MILLION-6914) 仍为「任务完成」，解决结果为「未解决」。 | 包子确认历史数据补齐和加载复测。火绒、北风确认分享提测。清月确认黄金配置的具体验证结论，产品确认发版窗口。 |
| 2026-11-10 | 产品管理后台 Jira 匹配 | [MILLION-6810](https://pm.ethbtc01.com/browse/MILLION-6810) 经办人为包子，状态「无」、解决结果「未解决」，最后更新 10 月 23 日，修复版本为「无」。工单描述未见 V1.0.4 库存费 Excel 导入内容，按标题检索未找到对应的独立工单。 | 确认由现有故事单承接还是另立工单，补齐开发和提测排期。 |
| 2026-11-10 | 互抵平仓返佣 Jira 复查 | [兼容故事单](https://pm.ethbtc01.com/browse/MILLION-7281)、[开发单](https://pm.ethbtc01.com/browse/MILLION-7295) 和 [测试单](https://pm.ethbtc01.com/browse/MILLION-7296) 状态均为「无」、解决结果均为「未解决」。Jira 开发单经办人为云锦，测试单经办人为上官云。 | 对齐群内测试环境已部署一版的进展和 Jira 状态，确认成对成交样本和测试时间。 |
| 2026-11-10 晚 | 资金划转优化 | [主测试单 MILLION-6809](https://pm.ethbtc01.com/browse/MILLION-6809) 仍在 QA，经办人清月。45 个直接关联工单中，39 已关闭、2 已修复但未关闭、4 待修复。开发群确认划转页账户余额取接口 `balance`，净值另用 `equity`。划转话题里火绒确认接手现货划转选不到美分账户。 | 林风处理 [Android 美分余额显示横线](https://pm.ethbtc01.com/browse/MILLION-7391) 和 [Android 理财划转资产缺项](https://pm.ethbtc01.com/browse/MILLION-7384)。火绒处理 [Web/H5 缺少合约或理财账户](https://pm.ethbtc01.com/browse/MILLION-7392) 和 [Web/H5 缺少美分账户](https://pm.ethbtc01.com/browse/MILLION-7401)。各端回归后确认是否与多账户同批发版。 |
| 2026-11-10 晚 | 多账户 QA、设计走查与报价配置 | [多账户主单](https://pm.ethbtc01.com/browse/MILLION-7116) 仍在 QA，74 项直接关联工单的状态分布与上一轮一致。静静预计当天给出 Android、iOS、H5 首轮走查，[走查单](https://pm.ethbtc01.com/browse/MILLION-7381) 仍为「任务待解决」。包子已同步生产报价时间配置，子良确认查看无异常。[iOS 分类排序](https://pm.ethbtc01.com/browse/MILLION-7171) 待测试，[Web/H5 分类排序](https://pm.ethbtc01.com/browse/MILLION-7164) 任务完成。 | 确认设计走查结果、QA 放行和发版窗口。生产报价配置同步单独记录，历史 K 线数据补齐与 [加载缺陷](https://pm.ethbtc01.com/browse/MILLION-7299) 继续跟进。 |
| 2026-11-10 晚 | CFD BI 数据报表 | CFD 数据报表群内，尚宁确认未查到 CFD 结果发布表，包子表示会补，并在 18:59 请尚宁次日核对 `bi_result_publish`。 | 11 月 11 日核对补表和取数结果，确认第七章规则是否对齐。 |
| 2026-11-11 | Jira 核验范围 | Chrome 访问 Jira 超时，内置浏览器停在登录页。Lark 的 Jira 通知中未见可用于更新今日统计的消息。多账户 74 项、划转 45 项和历史 K 线缺陷均沿用 11 月 10 日晚的 Jira 快照。 | 恢复 Jira 访问后复查 [多账户测试单](https://pm.ethbtc01.com/browse/MILLION-7116)、[划转测试单](https://pm.ethbtc01.com/browse/MILLION-6809)、[历史 K 线缺陷](https://pm.ethbtc01.com/browse/MILLION-7299) 和 [产品管理故事单](https://pm.ethbtc01.com/browse/MILLION-6810)。 |
| 2026-11-11 | 多账户与财务兼容 | CFD 修点 bug 群补充确认，存量与新账户的字段值可以不同，后端按账号关联。子良反馈后端核对未见问题，财务侧取得数据后按口径转换。清月 09:02 发了视频，群内未见明确的文字复测或放行结论。 | 清月确认视频对应场景和 QA 结论，财务确认转换口径并用新旧账户样本核对。划转同批上线仍待确认。 |
| 2026-11-11 | 互抵平仓返佣复测 | 11 月 10 日晚闻人霄反馈测试入口未找到，子良随后通知再试。截至本次 Lark 复查未见入口复验或返佣测试结果。 | 闻人霄确认入口及成对成交结果，之后同步 [Jira 测试单](https://pm.ethbtc01.com/browse/MILLION-7296)。 |
| 2026-11-11 | 历史 K 线与 BI | 本次查看的群消息中，未见历史 K 线缺失月份补齐或 `bi_result_publish` 已可取数的确认。 | 包子确认补齐月份和连续滑动复测，尚宁复核补表后可见性与取数。 |
| 2026-11-11 上午 | 多账户／美分账户专项复查 | 10:37 静静确认三端首轮设计走查已交付。11:34 火绒确认 H5 目前收到的 UI 问题已改，后续再扫一遍。11:10 林风给出双账户可划转金额和币种字段。包子排查网关 499 并请各端确认用户提前离开页面时的请求行为，火绒反馈 H5 不主动取消。两套浏览器会话本次访问 Jira 均超时，统计沿用 11 月 10 日晚。 | 清月确认复测与放行，林风、北风确认 Android 和 iOS 走查整改，包子继续核对 499 的原因，产品确认划转同批发版安排。[设计走查表](https://fjpz154g3uwc.jp.larksuite.com/wiki/GS1owgwCPindbGkCPVYjs8OQp5f?sheet=SVjpjQ) · [多账户测试单](https://pm.ethbtc01.com/browse/MILLION-7116) |
| 2026-11-11 | 多账户及划转 Jira 复查 | Jira 已成功打开。多账户主单为「QA测试中」，74 项分布与上一份快照一致。[首次转入超 7 秒](https://pm.ethbtc01.com/browse/MILLION-7294) 仍由包子跟进，[美分账户验证](https://pm.ethbtc01.com/browse/MILLION-7375) 待修复且未分配，[UI 走查](https://pm.ethbtc01.com/browse/MILLION-7381) 进入「需求开发中」。划转主单增至 46 项，两项 Web/H5 缺失账户问题转为已修复，Android 美分余额显示横线转为处理中。 | 清月复测 [美分账户缺失](https://pm.ethbtc01.com/browse/MILLION-7401) 和 [合约／理财账户缺失](https://pm.ethbtc01.com/browse/MILLION-7392)。林风跟进 [美分余额显示横线](https://pm.ethbtc01.com/browse/MILLION-7391) 和 [理财划转资产缺项](https://pm.ethbtc01.com/browse/MILLION-7384)。北风跟进新增关联的 [iOS 划转记录币种筛选](https://pm.ethbtc01.com/browse/MILLION-7406)。 |
| 2026-11-11 晚 | 多账户 QA 与提审 | [主单](https://pm.ethbtc01.com/browse/MILLION-7116) 仍在 QA。较上轮 6 项转为已关闭，新增关联 [iOS 未激活美分账户通用 ID 未展示](https://pm.ethbtc01.com/browse/MILLION-7424)，北风已修复待关闭。清月问询划转兼容是否随包，林风确认已纳入 Android 走查修复包，北风反馈 iOS 设计走查修改完毕。 | 清月确认放行。11 月 12 日早会拟讨论提审及合入需求，审核通过后再约发版。 |
| 2026-11-11 晚 | 划转 QA | [主单](https://pm.ethbtc01.com/browse/MILLION-6809) 仍在 QA，较上轮已关闭从 39 项增至 50 项，唯一未关闭项 [MILLION-7421](https://pm.ethbtc01.com/browse/MILLION-7421) 已修复。 | 清月复测未开通 CFD 时的 iOS 账户选择弹窗并确认 QA 结论。 |
| 2026-11-11 晚 | BI、互抵平仓与产品后台 | CFD 数据报表群确认已在规则第八章补充 `ods_cfd_result_batch`、`ods_cfd_result_publish`、`ods_cfd_result_quality`。包子确认一期后端已上线。子良 15:02 请闻人霄复验互抵平仓。[历史 K 线缺陷](https://pm.ethbtc01.com/browse/MILLION-7299) 仍待修复，[产品管理单](https://pm.ethbtc01.com/browse/MILLION-6810) 状态仍为「无」。 | 尚宁复核取数，闻人霄确认返佣验证结果，包子确认历史数据补齐和库存费导入排期。 |
| 2026-11-12 | 多账户、划转与发版 | CFD 修点 bug 群确认旧 iOS／Android 包在测试环境连接新后台后，开户、划转、交易、平仓和历史记录均正常。子良确认普通更新。发版群下发 M 站 1.1.8 双端 Checklist。 | 漫漫跟进 [Android Checklist](https://pm.ethbtc01.com/browse/MILLION-7469)，雪月跟进 [iOS Checklist](https://pm.ethbtc01.com/browse/MILLION-7470)。核对生产接口和 2000X 配置切换时点、正式提审及上线安排。 |
| 2026-11-12 | 返佣、BI 与福利单 | 闻人霄确认互抵成交验证通过，云锦确认 M 站已发生产。尚宁确认三张 BI 结果表已补齐。福利单会议核对了用户报名和 MT5 先入账再扣回后分成造成的流水理解歧义。 | 子良确认生产入口与回归，尚宁验证报表取数，福利单报名方案和流水说明待确认。 |
| 2026-11-12 | 生产历史告警 | 包子识别两笔告警为 8 月 28 日历史事件，判断可能是无效测试数据，云锦已取消这两笔重试。 | 如再次出现，核对来源及数据。 |
| 2026-11-13 | Lark 复查 | M 站 1.1.8 已分配 Checklist，正式提审、上线和生产入口开放待确认。两融平台经营数据后台未找到可确认的交付节点。 | 本轮按 Lark 消息更新，缺陷统计引用 11 月 11 日晚的 Jira 快照。 |
| 2026-11-13 | V1.5 交易、行情与分享 | 产品确认已封板提测。 | QA 验收结果和发版窗口待确认。 |
| 2026-11-13 | M 站 1.1.8 与 CFD BI | 发版 Checklist 群更新 Android 和 iOS 测试包。包子在 CFD 数据报表群确认多账户相关后端已上线，BI 可以开始开发。 | 双端 Checklist 结果、App 正式提审及上线时间待确认。[Android Checklist](https://pm.ethbtc01.com/browse/MILLION-7469) · [iOS Checklist](https://pm.ethbtc01.com/browse/MILLION-7470) · [BI 规则](https://fjpz154g3uwc.jp.larksuite.com/wiki/WfG9wZ2bci6BFtk7ZaBjog7XpSh) |
| 2026-11-13 | 福利单与下单预检 | 贝壳确认福利单活动已在后台关闭，子良承接整改梳理。CFD 修点 bug 群确认去掉报价 60 秒过期逻辑，仅在下单时校验。 | 确认福利单整改 PRD、存量额度处理及下单预检修改验证。 |
| 2026-11-14 | 报价时间配置 | 网页 Lark 开发群消息显示，子良发现部分产品的时间配置有误，计划修正后请包子同步生产与测试。 | 确认配置同步和告警复验。 |
| 2026-11-15 | 网页复查 | Lark 云文档可访问。产品管理后台页面仍列出 V1.0.4 PRD 和原型。Lark 网页消息在 Chrome 中未加载出会话，备用网页会话转到登录页，Jira 主单访问超时。 | 复查双端 Checklist、正式提审、报价配置同步和福利单整改。现有缺陷数字来自 11 月 11 日晚的 Jira 快照。[产品管理后台](https://fjpz154g3uwc.jp.larksuite.com/wiki/YIzqw0USfishz7kOBFojVS80pTd) |
| 2026-11-16 | 上线确认 | V1.5 交易、行情与分享及 [CFD 互抵平仓返佣兼容](https://fjpz154g3uwc.jp.larksuite.com/wiki/BY5swXHeZiDaIHkn9fJjgEHqpIg) 均已上线。 | 跟进上线后回归。报价时间配置同步、历史 K 线缺失月份补齐及[加载缺陷](https://pm.ethbtc01.com/browse/MILLION-7299)复测待确认。 |
| 2026-11-22 | CFD 优先需求调整 | 明确三项优先跟进：佣金返佣培训并完整测试；福利单仅限 App 下单；同一 UID 支持多个标准账户和多个美分账户。 | 分别确认负责人、排期和验收结果。 |
| 2026-11-24 | 三项优先需求复查 | 已读取网页 Lark。福利单以 11 月 23 日 V1.3 为准，仅 App 下单。多账户开户规则已细化，包子回复下周可上，准确日期待确认。CFD 返佣培训与完整测试待确认。 | 确认评审、工单分工、提测与培训计划。 |
| 2026-11-23 | 其他 CFD 测试 | 包子确认负余额清零功能已部署 M 站测试环境，请清月测试。11 月 19 日产品管理后台也已部署测试。 | 清月确认两项测试结果。 |
| 2026-11-25 | 股票新增跟进 | 新增股票现金独立拆分、拆股／合股支持两项，纳入当前跟进重点。 | 确认需求范围、负责人、开发与验收排期。 |
| 2026-11-27 | 现货杠杆与 CFD 核查 | 网页 Lark 消息页重载后仍空白，云文档可读，Jira 访问超时。在线福利单文档现为 V1.4，支持 App／Web，与早前 V1.3 口径已有调整。 | 今日实际提测、放行和上线情况待核实，沿用 11 月 26 日已读取的会议计划。 |
| 2026-11-26 | 现货杠杆异币种还款 | 群内识别异币种还款涉及现货抛售的交互缺口。当天已形成 V1.1 还款展示补充及交互原型，覆盖支付币种、预估卖出／净到账、部分还款、超额、失败与结果未知。 | 研发确认评审接收、接口执行与资金预留规则，以及对联调、提测工期的影响。 |

| 2026-11-28 | 现货杠杆进度同步 | 后端第一批接口计划 11 月 30 日可联调；H5 页面已完成，同日开始联调；App 尚未开始，预计同日启动；测试用例暂定 12 月 4 日评审。 | 补 PC 资产稿、一键还款设计，整理产品文档和 Figma，处理测试评论，并将现货杠杆数据纳入盈亏分析总览。 |

| 2026-11-29 | 现货杠杆与 CFD 跟进 | 网页 Lark 重载后未显示会话，Jira 后端工单访问超时。现货杠杆按 11 月 28 日产品同步记录推进：11 月 30 日后端第一批接口可联调、H5 开始联调、App 预计开工，12 月 4 日暂定评审测试用例。 | 11 月 30 日核实接口交付范围、H5 联调及 App 开工。CFD 福利单原计划 11 月 27 日上线、多账户原计划 11 月 28 日提测及 12 月 1 日上线，实际结果待确认。 |
| 2026-11-29 再次核验 | 网页 Lark 加载 | 按每次更新先加载网页 Lark 的要求，重新打开消息页、重载并等待项目群列表。页面仍停在加载状态，截图亦超时，本轮未读到新消息。 | 现货杠杆以 11 月 28 日产品同步为基线，11 月 30 日接口与 H5 联调、App 开工仍为计划；CFD 提测及发布结果待核实。 |
| 2026-11-29 网页复核 | 现货杠杆与 CFD | Lark 网页已恢复。核对到还款接口变动提示、全仓全部还款 V1.3 方案和昨日进度，福利单改为 11 月 30 日早发布，美分返佣存量异常计划同日修复，iOS 多账户测试包已提供。 | 11 月 30 日确认现货首批联调、App 开工、福利发布回归及返佣修复。 |

| 2026-11-30 | 其它事项每日跟进 | 新增现货杠杆字体样式修改、现货拖动条热区、现货选择 100% 无法下单三项，列入独立的每日重点跟进板块。 | 三项由林风负责，排期、修复及验收结果待确认。 |
| 2026-12-01 | 网页核查 | 已打开网页版 Lark，读取会话列表及重连均超时。现货杠杆 11 月 30 日的接口交付、H5 联调与 App 开工，以及 CFD 福利单发布、美分返佣修复和同类型多账户上线结果待核实。 | 核对实际交付、发布及回归结果。林风负责的三项其它事项暂无可核实的处理进展。 |
| 2026-12-02 | 网页 Lark 复查 | 福利单 11 月 30 日上线，同类型多账户 12 月 1 日上线，生产回归待确认。现货杠杆 App、H5 还款流程已与产品对齐，前端工作量有变化，实际联调与开工日期待核实。 | 文曦回归福利单，已反馈出入金待核实期间继续划转，资产未计入统计。莱德确认多账户发布并请清月做生产回归，各端覆盖待核对。美分返佣修复及林风三项待核实。Jira 工单页面未返回可核实的状态。[福利单需求](https://fjpz154g3uwc.jp.larksuite.com/wiki/LGtYwa0dNiThiNkykWajLXORpSh) · [多账户需求](https://fjpz154g3uwc.jp.larksuite.com/wiki/AhkNwSHYdiHBUdkyG1Xj5DFlpbe) |
| 2026-12-02 | 需求池上线清理 | 对照 Lark「已上线需求」，移出初始清单的 12 项。M1.4 财务流水日志、余额日结算与月结数据、测试账号流水标记共 3 项；M1.5 产品管理、自动化仓息共 2 项；V1.5 美分账户、2000 倍杠杆、交易展示改版、PC Web 行情、持仓分享、历史 K 线导入共 6 项；另有市场调研 1 项。 | 进行中需求剩 23 项。上线及独立回归事项可查进展记录。[已上线需求](https://fjpz154g3uwc.jp.larksuite.com/wiki/DD9RweXuqiftSpksr5gjW5FIpxe?table=tblMKR5iBkhSLFTA&view=vewOzcSLCx) |
| 2026-12-03 | 现货杠杆与 CFD 网页核查 | 现货杠杆用例评审改至 12 月 3 日 15:30–17:30，联调碰头每天 17:00。12 月 2 日福利单群确认生产已发布一批改动，并请文曦回归。测试环境资金流水已增加福利单盈利分成和亏损补偿记录。 | 核对评审结果、实际联调、生产回归和美分返佣存量修复。林风三项待反馈。 |
| 2026-12-03 | 其它事项修复确认 | 产品确认林风负责的字体样式、拖动条热区和 100% 下单三项均已修复。 | 验收及回归结果待确认。 |
| 2026-12-04 | 现货杠杆用例与 PRD | 12 月 3 日用例评审已举行。12 月 4 日主 PRD 补 17 项执行口径，产品列出 6 组待核 UI。 | 核新版设计、QA 用例、全仓预估 MMR 接口及各端交包。 [评审纪要](https://fjpz154g3uwc.jp.larksuite.com/docx/NqwhdzTSXonzOPx3xETj8p5mpuc) |
| 2026-12-04 | CFD 需求池与生产告警 | 进行中需求仍为 23 项。08:16 M 站生产日结/月结异常告警为待处理。 | 核对影响范围、处理结论、美分返佣存量修复及生产回归。新 Jira 查询未返回可核实结果。 |
| 2026-12-05 | 现货杠杆单向持仓 | 形成开发与测试执行稿，补普通反向委托、平仓、在途委托及还款验收例。 | 分端、接口和 QA 覆盖待确认。 执行稿 |
| 2026-12-06 | 现货杠杆历史记录、福利单美分账户 | 补历史记录原型和字段说明。福利单美分账户 PRD 整理到 V0.4。 | 现货核设计和字段取数。福利单定首期范围、后端负责人和评审。 |
| 2026-12-07 | 福利单风险、风控后台与告警 | 文曦提示补偿配置可能存在套利风险。包子将再问风控后台进度。进行中需求仍为 23 项。 | 补偿与手续费对账、亏损后额度消耗、风控联调安排待确认。Jira 新查询未返回可核实结果。 |
| 2026-12-08 | CFD 福利单美分账户适配 | Jira 创建测试任务 8074，经办人为文曦。群里确认测试环境可验收，Web 初验未见问题，并已发 Android 测试包。 | 子良、文曦和研发统一净入金等号边界，确认 App 回归和生产发布记录。 [测试 8074](https://pm.ethbtc01.com/browse/MILLION-8074) |
| 2026-12-09 | 现货杠杆、CFD 走查 | 复核现货盈亏和计划委托字段、测试用例待办及 CFD 进行中需求。 | 子良、云锦和 QA 收口公式与接口精度，清月跟进走查 P0、P1 项。 [走查表](https://fjpz154g3uwc.jp.larksuite.com/wiki/O0hGwkeWGiwpsQkPZhdjrSByp2k) |
| 2026-12-10 | CFD 四组需求确认完成 | 用户确认福利单美分适配、佣金返佣与多账户财务对账、Lark 告警、账户与资金已完成。 | 更新当前跟进清单，M1.4 风控运营后台 7 项 P0 继续跟进。 |
| 2026-12-12 | CFD 风控后台 | 包子通知清月风控相关功能可以测试。 | 核对各模块接测范围。 [CFD 开发群](https://fjpz154g3uwc.jp.larksuite.com/next/messenger/) |
| 2026-12-14 | CFD 风险总览与现货杠杆 | 复核清月测试单为测试中，4 个直接关联缺陷中 2 已关闭、2 待修。现货侧确认借还设计与市价平仓推送有推进。 | 跟进 [快照缺陷](https://pm.ethbtc01.com/browse/MILLION-8221)、[经营总览缺陷](https://pm.ethbtc01.com/browse/MILLION-8220)，确认现货各端交包及 QA 回归安排。 |
| 2026-12-15 | 现货杠杆 PC 前端 | 核对 12 月 14 日晚建立的 PC 接续单。 | 泽凯确认经办，需核 PC 交包与联调批次。 [接续单](https://pm.ethbtc01.com/browse/MILLION-8243) · [原 PC 单](https://pm.ethbtc01.com/browse/MILLION-8193) |

## 前一日处理事项

### 2026-12-27

本轮复核范围内，未见现货杠杆或 CFD 重点工单在 12 月 27 日流转。

### 2026-12-26

- 12 月 26 日已确认强平尾差规则。平仓后账户净资产为正，剩余资产不足最小交易额时按正常留债处理。符合风险恢复条件后结束强平接管。再次触发时若无可处置资产，持续监控，不重复发起强平或收取强平费。
- 文曦、雪月继续现货杠杆客户端测试。[MILLION-7131](https://pm.ethbtc01.com/browse/MILLION-7131)

### 2026-12-25

- 现货杠杆发布 iOS、Android 测试包，H5 和 App 可走查。火绒提出 [MILLION-8817](https://pm.ethbtc01.com/browse/MILLION-8817) 的提额入口口径待确认。
- 12 月 25 日文曦完成回归，[MILLION-8456](https://pm.ethbtc01.com/browse/MILLION-8456) 转「测试通过」。
- CFD、股票跟单群同步评审后的修改，范围包括股票分仓、投入资金、强平关系、分润与后台查询。[CFD、股票跟单兼容 PRD V2.71](https://fjpz154g3uwc.jp.larksuite.com/wiki/FlLVwjfMWiavXTkgvu7j3eWPpjc)

### 2026-12-20

- 12 月 20 日更新跟单兼容 PRD 至 V2.53，整理业务规则与章节。 [跟单兼容 PRD](https://fjpz154g3uwc.jp.larksuite.com/wiki/FlLVwjfMWiavXTkgvu7j3eWPpjc)

### 2026-12-18（上一个工作日）

- 12 月 18 日确认现货杠杆 PC 进入开发、股票两融补发测试包、CFD 财务日志优化部署测试环境。代理商 H5 确认测试无问题，等 App 发版。 [现货杠杆 PC](https://pm.ethbtc01.com/browse/MILLION-8243) · [CFD 财务日志优化](https://pm.ethbtc01.com/browse/MILLION-8261)

### 2026-12-16

- 现货杠杆完成主流程走查，iOS 补发测试包。端侧继续对齐下单预检、借还 UI 和额度入口。 [客户端测试](https://pm.ethbtc01.com/browse/MILLION-7131)
- CFD 福利单测试单转为「测试通过」。本轮补确认已发生产，生产验证和 PX 同步待核。 [测试单](https://pm.ethbtc01.com/browse/MILLION-8209)

### 2026-12-14

- 23:27 建立现货杠杆 PC 前端接续单，关联原 PC 单及 Web/PC/H5 合单。 [PC 接续单](https://pm.ethbtc01.com/browse/MILLION-8243)
- 核对 CFD 平台风险总览处于测试中，直接关联缺陷 4 项，其中 2 项已关闭、2 项待修。 [风险总览测试单](https://pm.ethbtc01.com/browse/MILLION-8214)

### 2026-12-08

- CFD 福利单美分适配创建文曦的测试任务，补齐前端、活动后端、测试三个 Jira 入口。群里确认可做测试环境验收，Web 初验未发现问题。 [前端](https://pm.ethbtc01.com/browse/MILLION-8061) · [活动后端](https://pm.ethbtc01.com/browse/MILLION-8065) · [测试](https://pm.ethbtc01.com/browse/MILLION-8074)
- 云锦同步现货杠杆盈亏总览和计划委托接口变更。产品、研发和测试对齐借款精度、计算公式及待补用例。 [现货杠杆主 PRD](https://fjpz154g3uwc.jp.larksuite.com/wiki/Hnu9w0hsviDZHakDz0pjoclLp1e)
- 子良请清月跟进 CFD 走查表 P0、P1 问题。 [走查表](https://fjpz154g3uwc.jp.larksuite.com/wiki/O0hGwkeWGiwpsQkPZhdjrSByp2k)

### 2026-12-06

- 补现货杠杆历史记录原型、页签和字段说明，设计对话中已有原型。 字段说明
- 整理 CFD 福利单美分账户 V0.4 待评审稿及前端标注。 PRD
- 林风在发版论坛确认 Android 1.2.0 已在 Google Play 发布，iOS 最后可核为已提审。 [发版论坛入口](https://fjpz154g3uwc.jp.larksuite.com/next/messenger/)

### 2026-12-04（上一个工作日）

- 现货杠杆主 PRD 补 17 项执行口径，整理 6 组待核 UI。 [主 PRD](https://fjpz154g3uwc.jp.larksuite.com/wiki/Hnu9w0hsviDZHakDz0pjoclLp1e)
- 画师补股票两融 PC 部分界面，按交易、数据记录拆单，工单号待核。 [PC 设计稿](https://www.figma.com/design/WiGc3lSDqZgyw2V5VKrsle/WEB-%E8%82%A1%E7%A5%A8%E3%80%81CFD?node-id=6657-27722&t=SpKWa74XD6AiwF2P-1)
- 顾远舟确认行情搜索纳入 App 发版包，林风和北风分别同步 Android、iOS 提审。 [行情搜索 Jira](https://pm.ethbtc01.com/browse/MILLION-7839)

### 2026-12-03

- 文曦组织现货杠杆用例评审，产品汇总 17 项问题，覆盖交易、强平穿仓、费用、预警和资产口径。 [用例评审纪要](https://fjpz154g3uwc.jp.larksuite.com/docx/NqwhdzTSXonzOPx3xETj8p5mpuc)
- 股票两融对齐存量全量迁移、前端知悉弹窗和新用户开通流程。 [两融主单](https://pm.ethbtc01.com/browse/MILLION-6454)
- 林风的字体样式、拖动条热区和 100% 下单三项已确认修复。安卓永续流水展示已实现盈亏已有林风负责的 Jira，状态为任务待解决。 [MILLION-7415](https://pm.ethbtc01.com/browse/MILLION-7415)
- 代理商新增统计口径已与运营对齐，群内确认对应分支发布，H5 适配另批。

### 2026-12-02

- 现货杠杆同步六项卡点，已补阈值、VIP 额度与利率口径，并给出盈亏分析、PC 费率查询和财务流水资料。借款与交易限制规则待确认。
- 文曦更新用例评审日程，联调碰头会调整为每天 17:00。
- 福利单群通知生产改动已发布并请文曦回归。测试环境资金流水增加福利单盈利分成和亏损补偿记录。

### 2026-12-01

- 莱德确认 CFD 同类型多账户上线，并请清月做生产回归。
- 昀离确认现货杠杆 App、H5 还款流程已与产品对齐，泽凯反馈前端工作量有变化，仍争取按期完成。

### 2026-11-30

- 新增现货杠杆字体样式、现货拖动条热区、现货选择 100% 无法下单三项，负责人均为林风。
- 当天计划的现货首批接口与 H5 联调、App 开工、CFD 福利单发布和美分返佣存量修复，实际结果待确认。

### 2026-11-28

- CFD 福利单发布讨论最终改为 11 月 30 日周一早发布，待确认生产回归。
- 北风已提供同类型多账户 iOS 测试包，清月跟进验证。
- 美分返佣专项排查发现生产异常数据，子良安排周一修复存量数据。
- 发布全仓全部还款逻辑及交互原型 V1.3 评审草案，产品补稿由子良跟进，设计稿由昀离跟进。
- 产品同步现货杠杆开发与测试节点，H5 页面已完成，后端第一批接口及 H5 计划 11 月 30 日联调，App 预计同日开始开发。
- 测试用例评审暂定 12 月 4 日。
- 列出五项待办：PC 资产设计稿、产品文档和 Figma 整理、盈亏总览纳入现货杠杆、测试评论处理、一键还款设计稿。负责人和完成时间待确认。

### 2026-11-26

- 现货杠杆在群内建立风险反馈话题，识别异币种还款交互待补问题，形成 V1.1 展示补充和原型，待研发评审接收。
- CFD 上线会议计划福利单优化及客户端下单 11 月 26 日提测、预计 11 月 27 日上线；同类型多账户 11 月 28 日提测、预计 12 月 1 日上线。
- 福利单测试反馈下单参考价与 MT5 实际成交价不同可能影响福利判定，需跟进处理及复测。

### 2026-11-23

- 文曦提供福利单优化测试用例，产品发布 V1.3，明确仅 App 下福利单及服务端标记、来源和 TP／SL 判断。
- 发布同类型多账户开户需求并讨论排期，包子要求更新后同步文档，反馈下周可上。
- 同类型多账户本地评审稿更新至 V1.9，补充账号分组、划转标识及边界验收。
- 负余额清零已部署 M 站测试环境，等待清月验证。

### 2026-11-14

- 子良根据 Lark 告警定位到部分 CFD 产品的报价时间配置有误，计划修正后请包子同步测试和生产。同步完成及告警复验待确认。来源为 11 月 14 日已读取的 CFD 开发群网页消息。

### 2026-11-13

- V1.5 交易、行情与分享已封板提测，M 站 1.1.8 双端更新 Checklist 测试包。
- 多账户相关后端已上线，包子通知尚宁可开始 BI 开发。
- CFD 福利单已从后台关闭，进入整改梳理。
- CFD 下单预检确认移除报价 60 秒过期逻辑，保留下单校验。

### 2026-11-12

- 清月用旧版 iOS 和 Android 包回归开户、划转、交易、平仓和历史记录，核心链路兼容验证正常。子良确认普通更新。
- 下发 M 站 1.1.8 Checklist，Android 分给漫漫，iOS 分给雪月。
- 闻人霄验完互抵成交，云锦确认返佣兼容已发 M 站生产。另取消两笔历史告警事件的重试。
- 尚宁确认补齐批次、发布、质量三张 CFD BI 结果表。
- 福利单会议梳理了活动报名及 MT5 资金流水的用户理解问题。

### 2026-11-10

依据 11 月 10 日 Jira 快照及截至 11 月 11 日已读取的 Lark 消息整理。

| 事项 | 当日处理内容 | 当日结果与后续 |
| --- | --- | --- |
| 多账户缺陷修复 | iOS、Android 福利单跳转，以及 Android 账户图标／2000X 文案、CFD 命名共 4 项转为「已修复BUG」。 | 待 QA 复测关闭。[多账户测试单](https://pm.ethbtc01.com/browse/MILLION-7116) |
| 划转问题回归 | 当日更新的 10 项 CFD 相关划转工单均为「已关闭」，涵盖单位、资产取值、负资产、划转成功提示、未开户展示和入口交互等。 | 已关闭工单为 MILLION-6850、6857、6931、6934、6935、7040、7065、7068、7069、7203。[划转测试单](https://pm.ethbtc01.com/browse/MILLION-6809) |
| 划转余额口径与问题承接 | 产品与包子明确账户余额取 `balance`，账户净值取 `equity`。火绒接手现货划转缺少美分账户问题。 | 当日晚划转主单仍有 4 项待修复，林风、火绒分别处理。同批上线安排待确认。[划转优化](https://fjpz154g3uwc.jp.larksuite.com/wiki/PeXpw8kIfirBWVkFwDnjTPB0pob) |
| 报价时间配置 | 产品校准报价时间，包子先同步测试环境，再同步生产环境，子良查看确认。 | 生产配置已更新，历史 K 线数据补齐继续跟进。来源为 CFD 开发群。 |
| CFD 分类排序 | Web/H5 分类顺序工单转为「任务完成」，iOS 分类顺序工单进入「待测试」。 | iOS 由北风跟进测试。[Web/H5](https://pm.ethbtc01.com/browse/MILLION-7164) · [iOS](https://pm.ethbtc01.com/browse/MILLION-7171) |
| 页面细节调整与设计走查 | 火绒反馈点击热区已调整，切换账户前缺少账户数据的问题也已处理。静静安排 Android、iOS、H5 首轮设计验收。 | 页面修复待复验，首轮走查结果待确认。[UI 走查单](https://pm.ethbtc01.com/browse/MILLION-7381) |
| 互抵平仓测试入口 | 闻人霄 20:17 反馈找不到入口，子良协调供应商后于 20:44 通知重试。 | 待闻人霄确认入口及返佣测试结果。来源为代理商优化群。 |
| BI 缺表排查 | 尚宁反馈缺少 CFD 结果发布表，包子表示补表，并请尚宁次日检查 `bi_result_publish`。 | 11 月 11 日核对补表和取数结果。来源为 CFD 数据报表群。 |
| 协同项目——现货杠杆 | 林克团队内部沟通调整后的技术方案，产品讲解持仓监控与强平流程，UI 继续处理 App、H5、PC 页面，阿九与财务核对报表样式。 | 预计 11 月 11 日产品参与技术方案评审，各端等待 UI，文曦测试用例尚未开始。来源为现货杠杆群 11 月 10 日日报。 |
