# 教材对照与来源记录

[English](../en/docs/evidence.md) · **简体中文** · [繁體中文](../zh-TW/docs/evidence.md)

上期查核窗口截至 2026-12-01 24:00（台北时间）。余温原文与第四至第六式的条文于 2026-12-02 补查。[返回十一式](../README.md)

这份对照从原课程的四份 PDF 追溯每一招的出处。读者可以先查页码看原作者怎么说，再沿右栏链接查政策、产品机制与事件记录。[课程文本稿](course-text.md)

正式课程采《Claude 保号 11 式》26 页录课文稿，各式页眉注明该 PDF 的实际页码。下表的页码对应其他配套教材。[十一式正式讲稿](../README.md#lessons)

## 十一式的纸本出处与修订依据

页码由各 PDF 第一页起算。「专栏」指《小报童11篇专栏正文》，「讲义」指《学生讲义》，「检查表」指《检查表》。以下页码指各招正文。专栏第 1 页及讲义第 1–2 页另有全课目录。

| 原招与问题 | 专栏／讲义／检查表（页） | 原教材观点与本版采用依据 |
| --- | --- | --- |
| 01 金钟罩 · 租支持地区的电脑，能否取得使用资格？ | 2–3／2／1 | 保留注册前核对服务地区与账号持有人的提醒。依政策核对实际使用地点、组织条件。远程主机的地址只能证明主机所在位置。[地区政策](https://www.anthropic.com/legal/supported-regions) |
| 02 看破 · 「上千万」是多长期间的数字？ | 3–4／2／7 | 讲师把不同时期的社区消息整理成四段。官方透明度报告提供半年度总数。读数时须保存期间、计数单位与分母；同一时期的申诉及撤销总量，无法用来计算特定读者获恢复使用权限的几率。[透明度报告](https://www.anthropic.com/transparency/system-trust-reporting) |
| 03 读心术 · 政策是否承诺三次警告？ | 4–6／2–3／7 | 沿用查原文、生效日期及适用对象的方法。官方页枚举可能的账号停用原因和申诉途径；其中没有保证先警告几次，也没有承诺依「警告、限流、暂停、终止」逐级处理。[处分与申诉](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [官方变更说明](https://claude.com/changelog/cyber-safeguards-cryptanalysis) |
| 04 闭气功 · DNS、WebRTC 和浏览器设置各能解释什么？ | 6–7／3／2 | 保留网络、浏览器、客户端的排查顺序。出口 IP、代查网域的 DNS 解析器、设备时区描述不同环节。工具分数只反映该次检测及其算法。[水獭工具说明](https://shuita.xyz/check) · [七个工具](lessons/lesson-04.md#network-tools) · [判读依据](#network-readings) |
| 05 定身术 · 换网络后，旧的「住宅」标签或评分还适用吗？ | 7–8／3／3 | 原课程测过单一台湾线路；可留存日期、网络类型与测量结果供排错。供应商使用不同数据和刻度，原课程所提分数区间欠缺 Anthropic 将其用作登录门槛的证据。[MaxMind 定位精度](https://support.maxmind.com/knowledge-base/articles/maxmind-geolocation-accuracy) · [工具量表](#network-readings) |
| 06 三花聚顶 · 收不到短信、刷卡失败及申请退款，应找谁？ | 8–10／3–4／3–4 | 保留可持续使用的邮箱和手机。电话类型、账单地址、发卡国由各服务规则决定，拒付原因应依付款通知和银行记录核对。原教材提到的单一卡商与价格仅反映当时经验。退款按实际购买渠道分流。[手机验证](https://support.claude.com/en/articles/8287232-verify-your-phone-number) · [刷卡失败](https://support.claude.com/en/articles/9402418-why-was-my-card-declined) · [购买与退款](incident.md#refund-channels) · [iOS 扣款后恢复购买](https://status.claude.com/incidents/69zc2j27fhhf) |
| 07 别走火入魔 · 看到用量提示或 API 429，什么时候能再用？ | 10–11／4／4 | 原教材提醒读者留意入口及重置时间。个人方案依设置页查用量；API 要读错误正文及标头，才能区分短时速率和组织每月支出上限。每日聊天条数不能代替这些消息。[方案用量](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [API 限额](https://platform.claude.com/docs/en/api/rate-limits) · [429 判读](incident.md#api-429) · [Ultra 五小时上限的适用范围](https://claude.com/changelog/ultra-plan) |
| 08 过关斩将 · 身份验证、警告和账号停用各如何处理？ | 11–12／4／5 | 保留在产品内启动验证、记录通知和提交时间的做法。原教材枚举的升级、新购、更换卡片及环境变动，是课堂观察。个案应依本人看到的提示，决定要完成验证还是对处分提出复核。[身份验证](https://support.claude.com/en/articles/14328960-identity-verification-on-claude) · [处分与申诉](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) |
| 09 洗髓经 · 换机、账号停用、删除账号各要保留什么？ | 12–14／4／6 | 保留换机先备份，再注销旧设备的顺序。有处分争议时用受影响的原账号申诉；清理本机无法更动平台处分。删除账号不可复原，应先决定是否需要导出数据。[处分后可办事项](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [永久删除](https://support.claude.com/en/articles/9028421-delete-your-claude-account) |
| 10 破迷阵 · 十次转贴代表几个独立个案？ | 14–15／4–5／6–7 | 保留教材五问：原始来源、日期、样本、条件及反例。第二式与本式重述的两名学员是同一组故事；当事人帖子和引用它的十篇转贴仍只有一个原始来源。[跨站案例及证据界线](community.md) |
| 11 养气功 · 注册后应何时订阅或使用 Claude Code？ | 15–16／5（第 6 页另有摘要）／1–2（第 7 页另有收尾自问） | 原课程安排十四天的学习日历。查到的条款、用量与账务文档没有把第几天付费或每天对话数列为条件。保留日期、错误原文及处理结果三栏作个人记录。[个人条款](https://www.anthropic.com/legal/consumer-terms) · [方案用量](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [账务](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) |

### 《Day 0–14 工作表》页码

这份四页工作表是第十一式的实作材料。第 1 页概览注册日、第 1–3 天、第 4–7 天、第 8–14 天的原课程安排。第 2–3 页按日记录使用和异常；第 3–4 页列出异常时的处置，第 4 页供读者复盘。若遇到验证、限流或扣款问题，可在当天记下产品、通知原文和处理结果，再循第六至八式查证。政策条件有变时，依当时的官方页面更新记录。[自查与事件记录](incident.md)

## 指定网站与跨站查证

| 来源 | 本次读到的内容 | 引用界线 |
| --- | --- | --- |
| [水獭检测页与 FAQ](https://shuita.xyz/check) | 阅读工具首页及展开的 FAQ。网络五项与本机八项分开评分，各为 0–100。网站亦提供订阅比价入口。 | 引用站方对工具用途与盲点的说明。没有运行读者端检测，也没有账号处分数据可用来验证分数。 |
| [指定 X 搜索](https://x.com/search?q=claude&src=typed_query) | 2026-12-01 登录后已读取 Top 热门结果，另以中英文查找打开账号停用、恢复使用权限和验证相关原帖。 | 搜索页混有产品公告、广告和个人经验。具体帖子、证据限制与跨站对照见[社区查证笔记](community.md)。 |
| [Claude Code 团队成员的 X 帖子](https://x.com/trq212/status/2072079729331777817) | 作者说明当时的一项防滥用实验、回退变更与预计发布时间。 | 能引用当时所述处置；实际发布时点及现行规则需要另外查证。 |
| [Claude Code GitHub 回报 #80918](https://github.com/anthropics/claude-code/issues/80918) | 发文者表示账号收到恢复使用权限通知后仍无法登录。 | 单一当事人回报。适合提醒读者保存通知时间与实际结果，原始账号停用成因仍未知。 |
| [MaxMind 对定位误差的解释](https://support.maxmind.com/knowledge-base/articles/maxmind-geolocation-accuracy) | 数据供应商说明移动网络、数据源与代理出口会影响地理定位。 | 用来解释 IP 查找的局限。Anthropic 实际采用哪家数据以及如何判断个案仍未知。 |
| [Anthropic 透明度报告](https://www.anthropic.com/transparency/system-trust-reporting) | 报告列出 2026 上半年的账号停用、申诉与撤销件数。 | 引用时必须附统计期间。这些总数不足以还原单一事件、推算误封率或预测某人的申诉结果。 |

<a name="yuwen-x"></a>

## 余温的 X 长文与第四至第六式查核

余温（@gkxspace）的长文由 X 显示发表于 **2026-09-21**，作者在正文标记上次更新为 **2026-11-10**。本次于 2026-12-02 查阅 X 原文。作者回顾数次遭账号停用后调整设备、网络与账务的经过，也收录其他作者的建议及部分含推荐参数的产品链接。[余温 X 原文](https://x.com/gkxspace/status/2101993381303820704)

| 对应章节 | 作者看到了什么，或如何解释 | 官方条文与读者可核对的事 |
| --- | --- | --- |
| [第四式 · 网页与 WebRTC 的读数](course-text.md#course-04) | **个人测试。** 作者说同一次排查中，网页出口查找和 WebRTC 显示不同的公开 IP。这只记录了该次测试。 | 出口 IP、DNS 和 WebRTC 各自反映不同的连接环节。服务地区政策看操作者的实际所在地，并涵盖适用的组织条件；时区设置或远程主机的出口无法证明个人所在地。政策页标示 2026-11-12 生效。[WebRTC 技术说明](https://www.rfc-editor.org/rfc/rfc8828.html#section-3) · [支持地区政策](https://www.anthropic.com/legal/supported-regions) |
| [第五式 · 线路、设备与登录](course-text.md#course-05) | **作者偏好与推测。** 他偏好自管线路，把共享出口、时区和设备等视作可能的账号停用因素。文章没有提供平台的个案原因或对照测试。 | Claude 可使用同一邮箱跨设备登录。会话页的位置以 IP 估计，可用设备、浏览器与最近活动时间辨认会话。查到的官方文档未把固定或住宅 IP、特定时区或清理本机数据列为恢复账号的条件。收到停用通知时，从原账号查看申诉选项。[跨设备登录](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) · [查看登录会话](https://support.claude.com/en/articles/13124001-managing-your-active-sessions) · [官方申诉流程](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) |
| [第六式 · 邮箱、号码与付款](course-text.md#course-06) | **作者的做法。** 作者说他曾用 Gmail 注册，并谈到个人偏好的号码与卡片。对其他邮箱或卡片能否使用的推测，没有逐一核实。 | 官方提供 Google 登录及电子邮件登录。新账号须使用支持地区合格且可收短信的号码。个人条款要求完整、正确的账单信息。网页刷卡时，账单地址须与银行留存数据相符，账单地址所在国与发卡国也须一致且受支持；行动商店支付则依原购买渠道。[登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) · [手机验证](https://support.claude.com/en/articles/8287232-verify-your-phone-number) · [个人条款](https://www.anthropic.com/legal/consumer-terms) · [付款与拒付](https://support.claude.com/en/articles/9402418-why-was-my-card-declined) · [订阅账务](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) |

<a name="network-readings"></a>

## IP 检测结果的判读依据

2026-12-01 核对七个工具的公开页面与说明。这里记录各站能回答的问题，未采集读者设备的 IP 或测值。[返回第四式工具对照表](lessons/lesson-04.md#network-tools)

- **两站都给 80 分，意义可能相反。** Net.Coffee 的高分代表站方给予较高信任，Scamalytics 的高分代表它估计诈欺风险较高。后者可能参考相关网段的记录。共用公开 IPv4 的订户也可能有多位，仅凭这个地址无法辨认是哪位订户做过哪件事。[Net.Coffee](https://ip.net.coffee/claude/) · [Scamalytics 计分方式](https://www.scamalytics.com/products/) · [RFC 6269 第 12 节](https://www.rfc-editor.org/rfc/rfc6269.html#section-12)
- **网页出口与 DNS 解析器显示不同城市。** IP 定位是对网络地址的估算。网站收到网页请求时看到连接出口，DNSLeakTest 另行发出查找，用来辨认处理该查找的解析器。两个字段可以对应不同网络。要判断有没有偏离预期，先确认该设备原本应使用的 DNS 服务。[IPinfo 定位说明](https://support.ipinfo.io/hc/en-us/articles/30792505100050-What-is-IP-Geolocation) · [DNSLeakTest 测试原理](https://dnsleaktest.com/what-is-the-difference.html)
- **同一个画面可能列出多种地址。** IPLeak 分列网页连接和 WebRTC 可见的地址，CleanIP 也标示哪些字段来自直接观测、哪些属于推测。若用 IPFinal 的 Claude 专页，结果对应当次连到的测试节点。核对账号使用地区时，仍应查 Anthropic 公布的适用条件。[IPLeak](https://ipleak.net/) · [WebRTC 地址说明](https://www.rfc-editor.org/rfc/rfc8828.html#section-3) · [CleanIP](https://cleanip.io/who-am-i) · [IPFinal Claude 专页](https://ipfinal.com/claude/) · [官方支持地区](https://www.anthropic.com/legal/supported-regions)

## 附件保留了哪些内容

- **四份 PDF，共 33 页。** 学生讲义（6 页）提供章节骨架；十一篇专栏（16 页）提供案例说法；检查表（7 页）和 Day 0–14 工作表（4 页）提供读者要做的决策。当讲义写「经验」而检查表写成「必须」，本版回头查政策，只保留有出处的要求。
- **图卡与演示文稿。** 19 张 PNG 包含十一张章封、七张引入图及一张母片。ZIP 内的十一张章封与外层相同。章封提供招式名称；来源介绍图将官方、社区与台湾单一线路实测区分，这个差异保留在表中。
- **书面查核范围。** 本轮逐章对照使用四份 PDF 及既有公开稿。原作者确认录音与文档内容相同，因此以书面教材核对章节和页码。
- **聊天备份。** 25 份聊天跨越 Claude 与其他主题，另有记忆及个人设置档。与本题直接相关的讨论集中在养号建议、台湾网络环境、社区帖子解读及账号验证。相同建议在聊天、演示文稿和专栏重复，只算同一条线索。其他平台的规则、个人文件与课程商业规划均未作为 Claude 规则的证据。

## 怎么提交勘误

在项目的 Issue 或 Pull Request 附上**招式编号、原句、建议改文、一手来源链接及查阅日期**。个案请标明产品与方案，例如个人网页版或 Console API；若官方页面因地区而异，也请写明所见版本。个人申诉请走官方私密管道，公开勘误只需要屏蔽个资后的必要信息。
