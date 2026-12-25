# 各大模型厂商 Harness 适配说明

核心逻辑只有一份（system-prompt.md + SKILL.md），各平台差异只在「指令放哪、文件怎么传、浏览器工具叫什么」。按下表导入即可。

| 平台 | 导入方式 | 浏览器/投递能力 |
|---|---|---|
| Muse（Anthropic） | Claude Skills 上传 SKILL.md 包；或 Projects 指令粘贴 system-prompt.md，知识库上传 templates | 有浏览器/Computer Use 时可自动刷岗投递；否则助手模式 |
| ChatGPT / OpenAI | 自定义 GPT 的 Instructions 粘贴 system-prompt.md，Knowledge 上传模板；Agents SDK 用 system-prompt 作 instructions + tools.json 工具定义 | 有浏览/Operator 时可自动操作；API 需自接浏览器工具 |
| Gemini（Google） | Gems 指令粘贴 system-prompt.md；Vertex AI Agent 用 system instruction + functionDeclarations（由 tools.json 映射） | 需自接浏览器工具 |
| WorkBuddy（腾讯） | 专家·技能·连接器 > 技能 > 上传技能，选本包 zip；开启浏览器操控，任务时 @浏览器操作 | 原生支持自动刷岗投递 |
| CodeBuddy / OpenClaw | 导入 SKILL.md 技能包 | 取决于浏览器插件 |
| DeepSeek | 对话系统提示粘贴 system-prompt.md；API 用 system message + tools.json（OpenAI 兼容） | API 需自接浏览器工具；网页版为助手模式 |
| 通义千问 Qwen（阿里） | 智能体/百炼应用系统提示粘贴 system-prompt.md，工具用 tools.json | 百炼可接插件；自动投递需浏览器插件 |
| Kimi（月之暗面） | Kimi+ 智能体指令粘贴 system-prompt.md，上传模板文件 | 助手模式为主 |
| 智谱 GLM | 智能体中心创建智能体，指令粘贴 system-prompt.md | 取决于平台工具 |
| 豆包（字节） | 创建智能体，设定粘贴 system-prompt.md | 助手模式为主 |
| 文心一言（百度） | 智能体平台创建，指令粘贴 system-prompt.md | 取决于平台工具 |
| 讯飞星火 / 腾讯混元 / MiniMax / 阶跃星辰等 | 系统提示粘贴 system-prompt.md；API 用 system message + tools.json 映射 | 需自接浏览器工具 |
| 本地模型（Ollama / LM Studio / vLLM） | system prompt 载入 system-prompt.md，工具按 OpenAI 兼容格式接 tools.json | 需自接浏览器工具（如 Playwright MCP） |
| MCP 生态 | 用任意浏览器 MCP Server 实现 tools.json 里的 browse_jobs/apply_job/check_hr_replies/reply_to_hr | 完整自动投递 |

## 能力分级（诚实说明）

- 完整自动：平台有浏览器操作工具（WorkBuddy、带 Computer Use/Operator 的平台、接了浏览器 MCP 的 API）→ 刷岗、投递、查回复全自动。
- 助手模式：平台只有对话和文件 → Agent 做筛选建议、改简历、写打招呼语、生成 HR 回复，用户手动在 BOSS 操作。
- 无论哪种，登录扫码验证码都由用户本人完成；Agent 不索取密码。

## 文件对应关系

- system-prompt.md：所有平台通用指令（粘贴用）
- SKILL.md：支持技能包的平台（Claude Skills / WorkBuddy / OpenClaw 等）直接导入
- tools.json：OpenAI 兼容工具定义，其他厂商按表映射
- templates/：求职档案、基础简历、每轮清单模板
- references/hr-reply-playbook.md：HR 对话智能回复手册
