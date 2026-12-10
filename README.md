# 为什么同一台手机上的两个 Muse 账号功能不同？语音、邮箱与订阅实测

## 2026-12-10 交接｜账号分配原因仍未获官方确认，新增香港开服反证与 IP 送中排查

核心问题仍为两项：主账号为何未获分配 Voice / Live Avatar / Muse Mail / Power 订阅资格，以及是否存在可验证的恢复办法。客户端排查已收口，当前等待工单回复。

### 账号对照与功能开关实测

- **同机切号对照**：在同一台备用 Android 设备的 Chrome 普通窗口内按「小号 → 大号 → 小号」切换，功能随账号出现、消失、再出现，确认差异完全绑定账号而非客户端或缓存，无需重复这轮对照。
- **页面运行值实测**：同机环境下，小号页面收到语音开关 `572a7c97=true`、Live Avatar 开关 `2975fa50=true`；大号两项均明确为 `false`。两边运行值分别为全开、全关。
- **静态校验**：电话与选音色共用语音资格；Live Avatar 需自身开关为真；邮箱资格单独检查。
- **邮箱可用性校验**：邮箱查询接口在小号返回 `true`、大号返回 `false`。按页面前端逻辑，大号结果对应 `email_not_enabled`（原始错误响应未直接捕获）；大号此前曾成功使用过 `@muse.ai` 邮箱，后失效。
- **Upgrade 页差异**：小号网页端正常显示 `$16/月` Power 档（直接准入）；大号无 Power 档，仅可购买 `additional tokens`（早期通过候补名单准入）。

### 2026-12-10 新增线索：香港开服反证、GeoIP 漂移与社区案例

- **香港正式开放反证**：Meta 于 2026-12-10 正式在香港上线 Muse，据 [Price.com.hk 报道](https://www.price.com.hk/news/2026/12/10/12/meta-launches-muse-in-hong-kong)，香港区首发即包含完整订阅档——Power 计划 `HK$128/月`（每周 5 亿 token、运行 Muse Wonder）、Maximum 计划 `HK$628/月`（每周 30 亿 token）及无期限额外 token 包（`HK$68`–`HK$628`），并接入首批 8 家本地合作平台（Agoda、HKMovie、Keeta、KKday、Klook、OpenRice、THE GULU、Trip.com）。首发通稿未宣布 Voice Mode 与 `@muse.ai` 邮箱同步全量开放。
  - **推断**：香港区并非“无 Power 档”的残血区。大号连 Power 档均缺失，说明问题并非单纯归因于“香港区尚未完整支持”，而更像底层卡在早期 waitlist 历史画像、CN 区域标记或账号资格漂移。
- **Meta 内部 GeoIP（“IP 送中”）与账号地区对照**：
  - Meta 广告页对大小号均显示 `CN`。
  - 两个账号的登录活动都出现过地区识别偏差。其中，功能完整的账号也有与预期地区不一致的登录记录。
  - **解读**：登录记录中的地区偏差可以与功能可用同时出现。现有证据无法确定平台定位数据的来源，也无法区分早期准入记录、地区资格和其他服务端分配因素。
- **公开文档与社区佐证**：
  - [Meta 官方订阅帮助](https://www.meta.com/help/subscriptions/1021145227643680/)与[入门指南](https://www.meta.com/help/superintelligence/1331373868832401/)均说明订阅与语音功能受地区、账号及 18+ 年龄条件限制，不保证全地区同步开放。
  - `r/MuseAgent` 近期出现高度相似案例：有用户已创建并正常使用 `@muse.ai` 邮箱一天后突然回退为 `not eligible`（[社区讨论](https://www.reddit.com/r/MuseAgent/comments/1yeif0t/my_muse_mail_mailbox_worked_for_one_day_then_my/)），分析指向服务端重跑资格校验在查邮箱前即拦截（原邮箱未必被删）；另有老号长期未获得语音而新号直接可用（[社区讨论](https://www.reddit.com/r/MuseAgent/comments/1ye6ahi/why_muse_calling_option_still_not_avaliable_to/)），以及补齐 18+ 年龄验证后功能即时解锁的个案（[社区讨论](https://www.reddit.com/r/MuseAgent/comments/1xuw4ov/video_call_not_working/)）。

### 当前处理状态与后续接续条件

- **已提交工单**：已向 Muse 提交工单，请求核查大号地区/资格开关并恢复 Power 档、邮箱与 Voice。
- **暂不执行破坏性操作**：Meta 账号删除存在 30 天冷静期，`Reset Muse` 不更换底层账号，暂不走删号重注册；USB 临时调试转发已关闭，不再折腾客户端排查。
- **低成本观察项**：
  1. 在 Meta Accounts Center 顺手核对大号生日/18+ 年龄状态是否完整。
  2. 观察香港正式开服后 1–2 天内，大号 Upgrade 页是否自动刷出 `HK$128` Power 档。
- **接续条件**：待官方发布明确的账号资格规则，或客服就大号工单给出具体原因后再做对照。

---

## 2026-12-07 历史记录｜前端静态校验（运行值以 12 月 10 日实测为准）

在桌面 Edge 的 `muse.ai` 聊天页通过 DevTools 抓取已加载的前端 JS 文件，定位了公告、按钮与入口资格的判定逻辑：

- `2o8d7gf0kkamk.js`：`eu` 为 Voice 上线公告，`es` 决定公告是否弹出及分组。同文件存在两个 `ev`：`58320 / 408` 用于动画尺寸，`eX` 中的同名变量才参与通话按钮就绪判断与公告的 `canOpen`。
- `2qw4te_-0wd_q.js` 与 `05ti6-5_kf05k.js`：分别定义顶栏与输入框旁的 Call 入口。两处均在外层先判断是否渲染，再向按钮传入 `enabled: true`；布局与当前会话状态亦会影响入口展示。
- `3302ek2vjaok7.js`：定义模块 `543912`。`ll()` 对应 `R()`，要求 Voice 开关计算结果为真且环境为 `standard`；`en()` 在 `ll()` 基础上额外要求 `modelLock` 未锁定；`Ir()` 参与输入框旁布局判断。公告实验另走 `pw()` 与 `ZA()`。
- 主开关读取配置时传入的默认值为 `false`。

### 前端断点复测入口（备用）

在当前登录的 Muse 页面打开 DevTools「源代码」，展开 `3302ek2vjaok7.js`，于 `function R()` 的 `return e && "standard" === t` 行设置断点。页面命中后在「作用域 → 局部」读取 `e`（开关结果）与 `t`（环境）；若 `t` 为 `null` 则继续运行，待初始化完成后再读，读完移除断点并恢复运行。

| 运行值 | 判断口径 |
| --- | --- |
| `e = false` | 当前页面开关计算结果为关，具体成因由服务端资格决定。 |
| `t = "confidential"` | 当前会话环境未通过 `standard` 条件，即使开关为真亦不展示入口。 |
| `e = true` 且 `t = "standard"` | `ll()` 通过；若 Call 仍未出现，继续核对 `en()` 中的 `modelLock` 及入口布局、会话条件。 |
