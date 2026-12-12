# ADR 007 · 小程序整体架构与代码精简评审

2026-12-13 · 四项产品决策已确认 · 评审基线 `codex/fix-minapp-bug` / `a9e1183`

**保留微信原生框架、云开发和业务分包。** 以房间终局为战绩依据，统一个人中心、历史列表与圈子榜单的统计口径。先修复数据一致性问题，再清理冗余实现。以实际净减码量、功能和性能结果评价收益，不设固定减码比例。

## 已确认的产品决策

| 事项 | 已确认规则 |
|---|---|
| 战绩口径 | 自由房和圈子房按有效房间终局积分统计，单位统一为“场”。每个有效圈子房为圈子累计一场，每名实际参与者个人计一场，仍在圈内的参与者同时计入圈子成员战绩 |
| 记分入口 | 保留点击玩家转账。删除无入口的快捷、手动记分弹窗及专属代码，保留历史流水和转账共用能力 |
| 常胜将军 | 参加该圈至少 **3 场**有效对局才有资格上榜。按胜率、场次、总积分依次降序。总胜场冠军至少胜一场，按胜场、总积分降序，再按场次升序 |
| 解散圈子 | 有进行中的有效对局时阻止解散，未记分空房直接关闭。解散后标记 `dissolved`，清理成员关系及榜单，保留 `rooms`、`rounds` 和个人战绩，更新两处确认提示 |

一次有效记分至少涉及两名玩家的非零积分变化。房间发生过有效记分且已结束，才计入战绩。玩家实际参与后即使提前离房，仍按终局积分正、零、负分别记胜、平、负。未记分的空房和未参与记分的围观者不计场次。转账笔数、旧 `game` 轮次和三分钟走势分组均不直接充当场次。

[实施技术方案](../plans/2026-12-13-minapp-refactoring.md)给出写入顺序、存量处理、验收和回退条件。下文的源码问题描述基线行为，产品决策和技术设计尚未部署。

## 1. 规模与精简空间

范围按 [app.json](../../Minapp/app.json) 与 [项目配置](../../Minapp/project.config.json) 确定。主包包含首页和个人中心，三个分包分别承载对局、圈子和工具。共 11 个注册页面、3 个公共组件。云端计入前端直接调用的 11 个函数、配置定时触发器的 2 个函数及相关公共源码。

| 核心源码 | 文件数 | 物理行 | 有效行 |
|---|---:|---:|---:|
| 前端 JavaScript | 20 | 7,963 | 6,348 |
| WXML | 14 | 2,038 | 1,638 |
| WXSS | 15 | 5,199 | 4,433 |
| 云端 JavaScript | 15 | 2,625 | 1,938 |
| 合计 | 64 | 17,825 | 14,357 |

有效行按文件移除块注释、模板注释、空行及整行单行注释估算。排除仓库根目录 Web 项目、第三方依赖、构建产物、配置 JSON、备份、未注册旧页面、测试、调试与离线维护脚本。未计入的云函数仍可能在云端运行，不能依此判定可删除。

将每行去掉首尾空白，对连续相同片段保留首次出现，同一后续行只计一次。至少 6 行重复覆盖 1,039 行（7.2%），至少 10 行覆盖 721 行（5.0%）。两种统计相互重叠。它们能发现文本重复，无法判断业务等价，也不能直接当作可删除行数。

减半要消除约 7,179 行。即使把 1,039 行重复片段全部删除，还需精简约 6,140 行。当前证据不足以保证整体减半后功能与性能不变。

按同一有效行口径，9 份内联适配器、圈子详情旧统计方法、首页旧资料弹窗主要代码及调试日志，去除相互重叠后约覆盖 663 行（4.6%）。其中有些职责仍需保留，实际净减少量还要扣除新增实现。评估时将维护源码、上传包体和运行开销分别报告。

## 2. 架构判断

保留 [ADR 005](ADR_005_room_module_analysis.md) 中房间快照与轮次分离的设计。保留事务记分、实时订阅、离房重入、房主转移以及分包按需加载。麻将计算和骰子引擎独立性较好，继续留在工具分包。当前规模无需更换前端框架、增加全局状态库或拆分后端服务。

优先统一数据的写入责任。页面负责交互和展示，云函数执行身份校验、业务写入与结算，定时任务复用结算规则并刷新榜单。数据读取仍可使用现有数据库查询和实时监听。

| 业务对象 | 建议依据 | 兼容要求 |
|---|---|---|
| 用户身份 | 云端上下文返回的 OpenID | 本地临时 ID 仅用于初始化，保留已有身份匹配路径 |
| 房间与分数 | `rooms` 的玩家、房主、状态和当前分数 | 保留退出玩家的历史分数 |
| 记分明细 | `rounds`，内部按 `roomDocId` 关联 | 六位房号用于分享、输入和展示，旧记录先核实 |
| 成员关系 | `club_members` | 旧版列表依赖 `clubs.members`，切换前先对账 |
| 圈子统计 | `club_members.stats` 与 `clubs.stats` | 按有效房间累计，同一场只记一次，榜单可由成员汇总刷新 |
| 个人战绩 | `profiles.stats` | 历史列表按同一有效参与条件读取 `rooms`，来源不完整时保留原值并说明缺口 |

沿用 [ADR 006](ADR_006_room_lifecycle_and_id_standardization.md) 的展示房号与内部文档 ID 分工。现有 `rooms.clubId` 存圈子文档 ID，`club_members.clubId` 存数字圈号。业务入口明确转换，保留存量主键。实时轮次、积分明细和走势统一按 `roomDocId` 读取。

### 结算和历史读取

- 记分时在同一事务内写入积分流水、房间分数、玩家参与状态及活动时间。`hasParticipated` 为真表示实际参与，为假表示确认未参与，缺失表示旧数据待判定。终局为零的旧玩家需要核对流水。
- 手动与超时结算共用同一套写入，优先在单事务中提交房间终态、个人和圈子战绩。榜单在提交后刷新。存量已结束房间可能已经入账，禁止按字段缺失重复累加。
- [个人历史页](../../Minapp/subpackages/package_game/pages/history/index.js#L63)展示日期、玩家和终局分数，当前没有进入逐笔明细的交互。按已结束状态和本人实际参与过滤，再分页。用 [elemMatch](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/database/command/Command.elemMatch.html) 把身份和参与条件约束到同一个玩家。
- 解散终止圈子业务，个人历史不依赖圈子或成员文档继续存在。保留历史房间和流水会增加持续存储成本，也保留了核对真实平场的依据。

## 3. 影响数据正确性的问题

### P0 · 结算与个人战绩

[手动结算](../../Minapp/cloudfunctions/settleRoom/index.js#L69) 先把房间改为 `settled`。两人及以上的圈子房随后在[第 111 行](../../Minapp/cloudfunctions/settleRoom/index.js#L111) 读取未定义的 `clubRes`，在统计更新前抛错。重试遇到已结算状态直接返回成功。即使补齐圈子查询，状态与各项统计仍分开写入，部分成功后无法可靠续算。

自由房在个人统计前返回。[超时清理](../../Minapp/cloudfunctions/cleanupRooms/index.js#L39) 只更新房间状态。[个人中心](../../Minapp/pages/profile/index.js#L196) 只要已有正数总局数就优先展示汇总值，缺失时又会查询包括活跃房在内的记录。[个人历史列表](../../Minapp/subpackages/package_game/pages/history/index.js#L63) 仅按玩家 ID 查询，尚未排除活跃房、空房和围观记录。即使保留全部房间，汇总和列表也可能不一致。

[解散圈子](../../Minapp/cloudfunctions/dissolveClub/index.js#L61) 会删除成员、轮次与房间。删除途中失败只撤销圈子状态，已删数据无法恢复。即使累计场次已经保存，删除房间也会使[历史场次入口](../../Minapp/pages/profile/index.wxml#L45)对应的历史卡片消失。

### P0 · 成员关系不一致

[创建圈子](../../Minapp/cloudfunctions/createClub/index.js#L43) 和[进房入圈](../../Minapp/cloudfunctions/joinRoom/index.js#L197) 写两套成员数据。[主动入圈](../../Minapp/cloudfunctions/manageClub/index.js#L87) 写成员表并更新摘要，未同步旧成员数组。[我的圈子](../../Minapp/subpackages/package_club/pages/club/list/index.js#L137)、[详情身份](../../Minapp/subpackages/package_club/pages/club/detail/index.js#L646) 和入房预检仍读旧数组，成员管理读成员表。用户可能入圈成功后看不到圈子，或再次收到入圈提示。[列表模板](../../Minapp/subpackages/package_club/pages/club/list/index.wxml#L47)和[详情模板](../../Minapp/subpackages/package_club/pages/club/detail/index.wxml#L70)也直接读取旧数组。切换关系来源时，头像和人数须同步改读 `memberPreview` 与 `memberCount`。

### P0 · 环境路由不一致

[cloudApi](../../Minapp/utils/cloudApi.js#L6) 为开发版与体验版注入 `__env`。四处直调绕过此逻辑，其中[资料同步](../../Minapp/pages/profile/index.js#L443)、[进房](../../Minapp/subpackages/package_game/pages/room/index.js#L715)、[移除成员](../../Minapp/subpackages/package_club/pages/club/members/index.js#L322) 涉及写入，可能访问无前缀的正式集合。[身份同步](../../Minapp/subpackages/package_club/pages/club/list/index.js#L102) 当前仅返回身份。定时任务也需要明确目标集合。

## 4. 功能与维护问题

| 优先级 | 代码依据 | 实际后果 |
|---|---|---|
| P1 | [成员页](../../Minapp/subpackages/package_club/pages/club/members/index.js#L230) 定义两次 `loadMoreMembers` | 后者覆盖追加逻辑，触底重新读取第一页。清空搜索还会据本地长度误判余页 |
| P1 | [圈子详情](../../Minapp/subpackages/package_club/pages/club/detail/index.js#L920) 首屏刷新仍累加 `totalLoaded` | 从房间返回后再次下拉，可能跳页 |
| P1 | [建房时间](../../Minapp/cloudfunctions/createRoom/index.js#L100) 赋值为函数引用，未调用 `db.serverDate()` | 创建时间、排序和超时判断缺少可靠日期 |
| P1 | [详情数据](../../Minapp/subpackages/package_club/pages/club/detail/index.js#L912) 输出 `createTime`，[模板](../../Minapp/subpackages/package_club/pages/club/detail/index.wxml#L171) 读取 `createDate` | 历史卡片日期缺失 |
| P1 | [排名说明](../../Minapp/subpackages/package_club/pages/club/detail/index.js#L1735) 要求 5 局，[聚合任务](../../Minapp/cloudfunctions/aggregator/index.js#L236) 与部分前端计算使用 3 局 | 门槛和同分排序随计算路径而变 |
| P1 | [统计重建](../../Minapp/cloudfunctions/aggregator/index.js#L96) 包含转账，正常结算只取 `game` | 同一批记录重建前后局数与胜负可能不同。常规任务只读首批 100 个圈子 |
| P1 | [详情页](../../Minapp/subpackages/package_club/pages/club/detail/index.js#L199) 匿名注册，卸载传入未定义的回调，[事件总线](../../Minapp/app.js#L129) 会清空该事件 | 可能移除仍在使用的列表订阅，列表本身也缺少对应注销 |
| P1 | [创建圈子](../../Minapp/cloudfunctions/createClub/index.js#L8) 与[解散圈子](../../Minapp/cloudfunctions/dissolveClub/index.js#L3) 引用函数目录外的模块 | 单目录部署可能缺少公共源码，需按实际部署包确认 |

### 数据库与客户端契约

- [建房](../../Minapp/cloudfunctions/createRoom/index.js#L95)、[自由房积分恢复](../../Minapp/cloudfunctions/joinRoom/index.js#L297)和[成员校准](../../Minapp/cloudfunctions/manageClub/index.js#L215)在事务内用 `where` 查询，与[微信事务仅支持单记录操作的约束](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/guide/database/transaction.html)冲突。
- [个人战绩回退](../../Minapp/pages/profile/index.js#L228)与[走势图](../../Minapp/subpackages/package_game/pages/room/index.js#L1769)一次请求 1,000 条，超过[小程序普通查询单次上限 20 条](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/database/collection/Collection.limit.html)。总数与胜平负可能来自不同范围，走势也可能缺失早期记录。
- [房间列表监听](../../Minapp/subpackages/package_club/pages/club/detail/index.js#L427)与[成员监听](../../Minapp/subpackages/package_club/pages/club/detail/index.js#L485)使用了 [watch 不支持的 field](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/database/collection/Collection.watch.html)。[实时监听](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/guide/database/realtime.html)有独立限制，`limit(50)` 本身合法。
- [资料同步](../../Minapp/cloudfunctions/updateProfile/index.js#L45)整数组写回成员和玩家，可能覆盖入退圈、记分或离房变化。房主资料读写 `hostId/hostInfo`，而[建房](../../Minapp/cloudfunctions/createRoom/index.js#L113)写入 `host`。

## 5. 重构重点与性能收益

| 范围 | 基线物理行 | 改动重点 |
|---|---:|---|
| [房间](../../Minapp/subpackages/package_game/pages/room/index.js) | 3,933 | 清理快捷与手动记分专属代码，合并监听启停、身份和玩家视图，按需计算走势 |
| [圈子详情](../../Minapp/subpackages/package_club/pages/club/detail/index.js) | 2,529 | 统一榜单展示与分页刷新，清理无调用方法 |
| [云函数](../../Minapp/cloudfunctions/) | 2,625 | 统一环境、身份和结算逻辑，保持独立部署 |
| WXSS | 5,199 | 合并同类样式，业务样式留在分包 |

房间与圈子详情包含各自 JS、WXML 和 WXSS，不能与样式行数相加。

- [玩家点击](../../Minapp/subpackages/package_game/pages/room/index.wxml#L132)触发[转账](../../Minapp/subpackages/package_game/pages/room/index.js#L1394)。[快捷和手动记分](../../Minapp/subpackages/package_game/pages/room/index.js#L1148)缺少打开入口。清理其专属代码时保留转账调用的 `submitRound` 云函数和旧流水读取能力。
- 圈子详情 [982～1214 行](../../Minapp/subpackages/package_club/pages/club/detail/index.js#L982) 和 [1492～1547 行](../../Minapp/subpackages/package_club/pages/club/detail/index.js#L1492) 约 290 行。未发现 `calculateSmartRounds`、`calculateStatsFromClubMembers`、`calculateStatsFromClubLegacy`、`rebuildMemberStatsFromRooms` 的有效入口。当前 `calculateStats` 仍承担旧数据展示，需保留相应能力。
- 房间每次快照更新都生成并传输 [chartRounds](../../Minapp/subpackages/package_game/pages/room/index.js#L1112)，[走势图](../../Minapp/subpackages/package_game/pages/room/index.wxml#L542) 实际绑定 `chartFullRounds`。可省去无消费者的聚类与传输，保留实时数据和缓存失效。
- [个人中心](../../Minapp/pages/profile/index.js#L105) 首次加载与显示可能重复拉取统计。[入房预检](../../Minapp/cloudfunctions/joinRoom/index.js#L150) 重读相同房间。[圈子列表合并](../../Minapp/subpackages/package_club/pages/club/detail/index.js#L609) 对每条记录执行查找，可改为按文档 ID 建表合并。
- 9 个云函数内置不同版本的 `DBAdapter`。核心源码约 179 处 `console.log/debug`，优先去除频繁执行的整对象输出，保留必要错误信息。
- [骰子模板](../../Minapp/subpackages/package_tools/pages/dice/index.wxml#L50) 动态拼接样式名，麻将牌图按牌码生成路径。清理必须覆盖动态引用。

## 6. 实施顺序与限制

按数据正确性、冗余清理、云端公共逻辑、核心页面、样式与性能、实际验收六步推进。产品行为调整、缺陷修复与等价精简分开交付。历史数据改写、云端部署和正式发布需单独授权。

本评审以本地源码为依据。线上版本、云端触发器、实际数据覆盖率、设备性能和可实现的净减码比例尚未核实。切换成员关系、统计口径或删除旧字段前须取得相应证据。压缩排版、移走文件、删除注释或减少测试均不计入精简收益。
