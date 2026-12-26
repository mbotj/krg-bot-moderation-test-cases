# KRG BOT 群管机器人｜群管规则测试集

用 12 个独立检查点验证入群限制、欢迎语、关键词删除、群间隔离和公告投递。每一项都有前置条件、动作和预期结果，便于改动前后复测。

**[下载 Excel 表格](https://github.com/mbotj/krg-bot-moderation-test-cases/raw/refs/heads/main/moderation.xlsx)**　[查看群管机器人功能与套餐](https://krgbot.com/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_toolkits&utm_content=moderation)　[打开操作指南](https://krgbot.com/bots/community/guide)

## 准备两个隔离测试群

准备一个演练群和一个对照群，记录原始设置。用有权限的账号私聊机器人发送 `/admin`，进入群组管理，按群 ID 检查目标群与权限。请使用普通成员体验验证过程，管理员账号可能不受相同限制。

| 编号 | 检查目标 | 最容易忽略的一步 |
| --- | --- | --- |
| V01–V02 | 验证前限制、通过后放行 | 确认机器人具有限制成员的权限 |
| W01–W02 | 欢迎语开关 | 关闭后换一个首次加入的测试成员 |
| K01–K03 | 命中、误删、撤销 | 先记下处理动作，临时词仅用于演练 |
| G01 | 不同群独立生效 | 对照群不设置这条关键词 |
| A01–A03 | 预览与定向投递 | 只选择演练群，核对对照群未收到 |
| R01 | 还原规则 | 重新打开设置，检查临时规则已清除 |

## 如何判断一次误删

把演练群的临时词设为「演练推广词」，命中动作设为删除。用同一名已完成验证的普通成员依次发送「演练推广词」和「明天下午开会」。如果两条都被删除，K02 的实际结果选「删除」，表格会提示「需复测」。检查其他已启用规则和处理记录，每次只改变一个条件。

在 E 列选实际结果，F 列填执行人，G 列写时间和复测依据。只有现象一致并填了执行人才显示「通过」。选「不适用」会显示「跳过」，请写明原因。每轮另存一份，避免覆盖第一次失败的证据。

表格不会连接 Telegram。A02 需人工确认投递，务必核对目标群，演练内容不要包含真实用户资料。

## 防广告规则对照测试示例

准备两个只含测试成员的群，甲群开规则，乙群保持原样。选同一个普通成员账号，先通过入群验证，再分别发送测试文本。

| 文本 | 甲群预期 | 乙群预期 |
| --- | --- | --- |
| 规则中的专用测试词 | 执行已选动作 | 保留 |
| 不含测试词的日常问候 | 保留 | 保留 |

两个群都拦截时先检查规则适用范围。只有甲群连问候也拦截时，每次只停用一条测试规则并重试，以便找出误删来源。

[打开 KRG BOT 群管机器人上线自查](https://krgbot.com/bots/community/guide#self-check)

## 结合 KRG BOT 操作指南复核

[测试入群验证](https://krgbot.com/bots/community/guide#join-verification)　·　[检查群规则](https://krgbot.com/bots/community/guide#group-rule-check)　·　[核实管理操作](https://krgbot.com/bots/community/guide#moderation)

## 相关入口

[在 KRG BOT 开始创建群管机器人](https://krgbot.com/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_toolkits&utm_content=moderation#clone)　[16 种语言的产品手册](https://github.com/mbotj/telegram-group-moderation-bot-guide)
