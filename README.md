# 找实习 Agent（Internship Agent）

面向大学生的全自动找实习智能体：刷 BOSS直聘 岗位、筛选打分、核查公司风险、按招聘要求定制简历和打招呼语、投递、根据 HR 对话给出最适合的回答并跟进。

适配所有主流大模型厂商的 Harness：一份核心逻辑，多种导入格式。

## 功能

- **自动建档**：首次使用通过问答建立求职档案（目标岗位、排除类型、城市、薪资下限、出勤、每日上限、投递模式），并索取简历整理为基础简历
- **刷岗筛选**：按城市×关键词刷岗，逐个打开详情核实，硬条件淘汰 + 匹配分排序
- **公司风险核查**：公开信息查欠薪/失信/经营异常/债务/劳动纠纷，有信号淘汰，查不到标注未核实
- **定制简历**：按招聘要求改表达、顺序和侧重，绝不编造；缺口如实标注
- **专属打招呼语**：每岗一条，用真实经历作证据，不群发同一文本
- **两种投递模式**：全自动（符合规则直接投，投完汇报）/ 确认模式（清单先确认）
- **每日上限用户自选**：15（稳妥）/ 50（积极）/ 100（激进）/ 250（极高风险）/ 自定义
- **HR 对话智能回复**：读完整对话判断 HR 意图（索取简历/问技能/问到岗/约面试/谈薪资/拒绝等），选择最适合的回答策略；HR 没发信息不回复不追发

## 快速开始

| 平台 | 导入方式 |
|---|---|
| WorkBuddy（腾讯） | 专家·技能·连接器 > 技能 > 上传技能，选本仓库打包的 zip；开启浏览器操控，任务时 @浏览器操作 |
| Claude（Anthropic） | Skills 上传 SKILL.md 包；或 Projects 指令粘贴 `system-prompt.md` |
| ChatGPT / OpenAI | 自定义 GPT Instructions 粘贴 `system-prompt.md`；Agents SDK 用 instructions + `tools.json` |
| Gemini（Google） | Gems 指令粘贴 `system-prompt.md` |
| DeepSeek / 通义千问 / Kimi / 智谱 GLM / 豆包 / 文心一言等 | 系统提示粘贴 `system-prompt.md`；API 用 system message + `tools.json` |
| 本地模型（Ollama 等） | system prompt 载入 `system-prompt.md`，工具按 OpenAI 兼容格式接 `tools.json` |
| MCP 生态 | 用浏览器 MCP Server 实现 `tools.json` 中的工具 |

各平台详细说明见 [adapters/README.md](adapters/README.md)。导入后对 Agent 说「帮我找实习」开始建档，再说「刷一轮」开始找岗投递。

## 能力分级

- **完整自动**：平台有浏览器操作工具（WorkBuddy、带 Computer Use/Operator 的平台、接了浏览器 MCP 的 API）→ 刷岗、投递、查回复全自动。
- **助手模式**：平台只有对话和文件 → Agent 做筛选建议、改简历、写打招呼语、生成 HR 回复，用户手动在 BOSS 操作。

## 安全与隐私

- 登录、扫码、验证码由用户本人在浏览器完成，Agent 不索取不保存密码。
- 用户档案、简历、投递记录只用于本人求职，不分享不公开；本仓库不含任何个人数据。
- 改简历只改表达不编造；面试时间、薪资、offer 等承诺由用户决定。
- 自动化投递有平台风控风险，上限越高风险越大；出现频繁操作/验证码/账号异常立即停止。
- 请遵守 BOSS直聘 等平台的使用条款，合理使用自动化功能。

## 仓库结构

- `SKILL.md`：技能定义与执行手册（支持技能包的平台直接导入）
- `system-prompt.md`：通用系统提示词（所有平台粘贴用）
- `tools.json`：OpenAI 兼容工具定义
- `adapters/README.md`：各厂商导入说明
- `templates/`：求职档案、基础简历、每轮清单模板
- `references/hr-reply-playbook.md`：HR 对话智能回复手册

## 贡献

欢迎提交 Issue 和 PR：新增平台适配、改进筛选/回复策略、修复问题。贡献时请勿提交任何个人简历、档案或投递记录。

## 许可证

[MIT](LICENSE)
