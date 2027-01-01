# 自查表与申诉范本

[English](../en/docs/incident.md) · **简体中文** · [繁體中文](../zh-TW/docs/incident.md)

这份表可以拷贝到自己的笔记。账号电子邮件、账单和验证数据请留在官方私密流程。[返回十一式](../README.md)

## 平时只需要记三件事

| 时机 | 自查 | 自己留存的记录 |
| --- | --- | --- |
| 首次使用、旅行或工作地点改变 | 看当时实际所在地及组织条件是否符合政策；确认日后能打开登录邮箱。 | 查核日期、政策链接 |
| 订阅或更换方案 | 看购买渠道、方案、续订日期及负责付款的人；Team 用户找管理员确认席位。 | 管道、方案、下一次扣款日期 |
| 完成重要工作或准备换机 | 把必要成果与原始附件存到自己控制的位置。在账号设置查看设备，注销不再使用的会话。 | 最近导出日期、仍需备份的源文件 |

原课程的 Day 0、Day 7、Day 14 也可用作自行复核的日期。每天的聊天次数与等待天数无须记成达标条件。[用量说明](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [导出数据](https://support.claude.com/en/articles/9450526-export-your-claude-data)

## 遇到问题时

1. **保留原文。** 记下第一次发生的日期、时间、时区、产品、方案和画面原文。截屏先遮住电子邮件、付款数据及不相干的对话。
2. **找相符的处理管道。** 有重置时间就查「设置 → 用量」；收到扣款失败通知就查原购买渠道；多个功能都中断先看同时段的服务状态。若是单纯收不到登录信，查垃圾邮件及公司信件隔离区。[Claude 状态页](https://status.claude.com/) · [登录疑难排解](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
3. **处理明确的处分。** 收到警告且认为有误，请使用官方处分说明页「Warnings」段落所列的联系邮箱。个人账号若已停用，登录受影响账号并使用申诉表。组织遭暂停时依画面选「Request a review」。如果先前已收到恢复使用权限通知但仍无法使用，保存通知时间、再登录的时间及当下错误，接续同一件支持记录。[官方处分与申诉流程](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [其他支持](https://support.claude.com/en/articles/9015913-how-to-get-support)

**示例（虚构）**　周二 15:20（UTC）网页版仍可打开旧聊天，送出新消息时显示用量已满，预计 17:00 重置。17:05 可以正常送出。这份记录已足以归为用量事件。若同一人之后收到账号停用信，再为那次通知另开一笔记录。

<a name="refund-channels"></a>

## 有扣款、想退款或停止续订

先打开最近一张收据，确认付款由谁经手。改用另一台手机或登录网页，不会改变原订单的退款渠道。

这次跨年 iOS 购买故障中，官方请已扣款但仍看不到方案的读者重新打开 Claude，选择 **Settings → Billing → Restore purchases**。若第一次未成功，等几分钟再试，避免重复购买。[官方事故说明](https://status.claude.com/incidents/69zc2j27fhhf)

| 收据来源 | 退款申请与查核方式 |
| --- | --- |
| Claude 网页 | 以付款账号登录，从账号菜单打开 **Get help**，选 **Send us a message → Claude Refund Request**。依提示查退款资格及后续处理。[Claude 退款说明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) |
| Apple App Store（iOS） | 用当时购买的 Apple 账号登录，选择 **Request a refund**、理由及 Claude 订阅。Apple 审核并回复。若也要停止续费，另在 Apple 订阅管理中取消。[Apple 退款入口](https://reportaproblem.apple.com/) · [Claude 对 App Store 退款的说明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) |
| Google Play（Android） | 联系 **Claude Support** 审查退款资格。订阅已失效时，从 Google Play 收据找出 GPA 订单号，或提供与 Google Play 绑定的电邮；这些数据只交给官方支持。若也要停止续费，另在 Google Play 管理原订阅。[Claude 支持入口](https://support.claude.com/en/articles/9015913-how-to-get-support) · [Android 退款说明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) |

<a name="api-429"></a>

## API 回传 429 时，先读哪两项数据？

保留错误正文的 `message`、`error.details.error_code`（如有）和回应标头 `retry-after`（如有）。即使同样回传 429 和 `rate_limit_error`，等待时间也可能从几秒到下个月。下列判读适用于直接使用 Claude API 的请求。[API 限额文档](https://platform.claude.com/docs/en/api/rate-limits)

| API 回应 | 下一步 |
| --- | --- |
| 消息提到每分钟请求数、输入或输出 token 数，或请求量在短时间内增长过快 | 降低发送频率、错开大量工作。有 `retry-after` 时，至少等待标示的秒数再重试。[速率与流量限制](https://platform.claude.com/docs/en/api/rate-limits) |
| 消息明指组织已达 API 用量层级的**每月支出上限**；Messages API 的错误细码为 `enforced_spend_limit_reached`，且没有 `retry-after` | 请组织管理员到 Console 核对用量层级与每月上限。停止自动重试；等到次月 1 日 00:00 UTC（台北 08:00）额度重置，或由管理员依组织需要申请更高的层级。[支出上限说明](https://platform.claude.com/docs/en/api/rate-limits) |

如果只有状态码或只有缺少标头的截屏，先补齐错误正文。组织或工作区自行设置的预算上限还可能回传 400；Claude Code 专用工作区超过其上限，亦可能回传带 `retry-after` 的 429。先核对消息写的是哪一种上限，再决定要找组织管理员或调整请求频率。[组织与工作区预算设置](https://platform.claude.com/docs/en/api/rate-limits)

<a name="account-options"></a>

## 账号停用后要复核、导出，还是删除？

- **希望恢复使用。** 登录收到处分的原账号，打开受限画面的申诉表。若画面指出一个组织遭暂停，在该组织项目选 **Request a review**。[个人与组织处分说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)
- **希望保留现有数据。** 在受限画面查可用的自助导出选项。可导出范围会依处分类型而异；官方说明提醒部分数据可能受限。[账号停用后的导出选项](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [导出指引](https://support.claude.com/en/articles/9450526-export-your-claude-data)
- **确定永久离开。** 官方说明指出，删除后无法恢复账号、对话、项目和其他已保存数据。需要保留的数据先导出；若目的是请求恢复使用权限，应选上面的申诉入口。[永久删除账号](https://support.claude.com/en/articles/9028421-delete-your-claude-account)

<a name="check-restored"></a>

## 收到账号恢复通知之后

| 检查 | 私下记下 |
| --- | --- |
| 用收到通知的账号登录 | 恢复使用权限通知时间、登录时间、是否仍有受限提示。 |
| 开一个新对话，送出一则普通信息 | 实际收到回复，或画面显示的错误原文。只看到旧聊天时，先记为「可登录」。 |
| 打开原本受影响的产品，例如 Claude Code | 是否只有这个产品出错。若通知提到组织，记下受影响的工作区。 |
| 到原购买渠道核对方案 | 目前是 Free 或付费方案、最近一张收据、是否有退款或待处理扣款。先厘清原订阅，再决定是否重新付款。 |

若其中一项仍异常，把该项结果接到原支持记录。账务问题可依收据确认负责处理的服务商。[退款渠道](#refund-channels) · [社区原始案例](community.md)

## 申诉文本

将方括号换成自己的事实，删去不适用的句子。在官方表单指定字段填写账号数据；文本栏毋须重复附上证件、信用卡号、登录链接、验证码或密钥。[官方申诉表](https://claude.ai/restricted)

> 您好，我想请团队复核这个账号的停用决定。
>
> 我在［日期、时间与时区］使用［产品与方案］时，看到「［通知原文］」。当时正在［简述实际工作或触发画面的步骤］。
>
> 我想请求复核的具体理由是［说明你认为有误或需要厘清的事实］。我已确认［与本案有关、且确实已完成的检查］。
>
> 若需要补充数据，请告知应通过哪个官方管道提交。谢谢。

送出后，私下保留提交日期、案件编号（如有）与后续回复。公开指南只记载可核对的流程，实际处理时间与结果以官方个案通知为准。
