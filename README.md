# Skills

个人 Agent 技能库。每个技能一个顶层目录，入口为 `SKILL.md`。

| 技能 | 说明 |
|---|---|
| [`de-ai-voice`](de-ai-voice/SKILL.md) | 去掉中文文本里的 AI 生成痕迹与防御性文字：套话、伪对比、三连排比、拔高结尾、元话语、自我削弱、虚空反驳、限定词堆叠。不限体裁。 |
| [`paper-writing`](paper-writing/SKILL.md) | 中文学术写作与修改的体裁层：研究方案与投稿大纲、正文各章节、摘要与引言、审稿回复、投稿检查；文字判据依赖 `de-ai-voice`。 |

`de-ai-voice` 是通用底座，`paper-writing` 依赖它：文字判据在底座，结构、版式、引用与投稿检查在体裁层。两个目录要装在同一父目录下。

新增技能：建一个目录并写 `SKILL.md`（含 `name`、`description` front matter），再在本表加一行。
