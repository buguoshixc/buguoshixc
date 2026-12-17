<div align="center">

# 你好，我是 buguoshixc 👋

**华南理工大学（SCUT）计算机在读本科生 · 给 DeepSeek Harness / Antigravity 写插件，也写一些自己用得上的工具。**

<sub>页面上的每个数字都标了测量日期；取数方式见页尾。</sub>

</div>

---

<p align="center">
<a href="https://github.com/buguoshixc?tab=repositories"><img alt="repos" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fbuguoshixc&query=%24.public_repos&label=repos&color=24292f"></a>
<a href="https://github.com/buguoshixc?tab=repositories"><img alt="stars" src="https://img.shields.io/github/stars/buguoshixc?affiliations=OWNER&label=stars&color=24292f"></a>
<a href="https://mooncakes.io/package/buguoshixc/mooncalc"><img alt="mooncakes" src="https://img.shields.io/badge/mooncakes-mooncalc%200.5.2-2f4a8a"></a>
<a href="https://github.com/buguoshixc/mooncalc"><img alt="last commit" src="https://img.shields.io/github/last-commit/buguoshixc/mooncalc?label=last%20commit&color=6e7781"></a>
</p>

> **[mooncalc](https://github.com/buguoshixc/mooncalc)** —— 用 MoonBit 写的 Excel 兼容公式引擎：**510 个注册函数＝498 已实现＋12 书面降级**、**14,872 / 14,872 条真实 Excel 答案键全过**、native 与 wasm-gc 双后端，[mooncakes.io 0.5.2](https://mooncakes.io/package/buguoshixc/mooncalc) 已发布。目标不是「能算几个公式」，而是算得和 Excel 一样 —— 所以测试集不是自己造的用例。

四条线：**Antigravity / Claude Code 插件** —— 9 个自建仓库，覆盖外部代理编排、安全扫描、完成门禁、改动护栏、会话交接、极简约束、Jules 迁移、中文办公流与踩坑经验沉淀；**DeepSeek Harness 插件** —— 6 个自建仓库，覆盖推送、通知、讨论模式、推理等级、代码诊断与外部迁移；**MoonBit** —— 上面那个公式引擎；**顺手写的小工具** —— 每天自动采集校验 AI 优惠、Gemini 4 周期表速查与清理微信重复下载。

和 DeepSeek、Google / Antigravity 或 Anthropic 均没有隶属关系，这些插件都是个人项目。

## 📦 我在维护的东西

四种不同的东西，不是一张安装清单。

### 🧮 公式引擎

| 项目 | 说明 | 语言 |
|---|---|---|
| [mooncalc](https://github.com/buguoshixc/mooncalc) | Excel 兼容：510 个注册函数（498 已实现 + 12 书面降级）、14,872 条真实 Excel 答案键全过、native + wasm-gc 双后端；[mooncakes.io 0.5.2](https://mooncakes.io/package/buguoshixc/mooncalc) 已发布 | MoonBit |

### 🧩 Antigravity / Claude Code 插件

| 项目 | 说明 | 语言 |
|---|---|---|
| [agent-commander](https://github.com/buguoshixc/agent-commander) | Antigravity / Qoder 指挥官插件：通过持久 ACP 与 CLI 适配器编排 DSH、Claude Code、Codex、Gemini CLI 等外部编程代理，带分层权限、Git worktree 隔离、多节点工作流编排与统一控制面板 | TypeScript |
| [plugin-xray](https://github.com/buguoshixc/plugin-xray) | 插件安装前静态安全扫描与安装后完整性探针，输出带精确行号的 L1–L5 风险分级报告 | JavaScript |
| [proof-gate](https://github.com/buguoshixc/proof-gate) | 编程代理硬完成门禁：记录改动文件与验证命令退出码，拦截未经实测的完成声明并输出 5 行验收回执 | JavaScript |
| [blast-radius](https://github.com/buguoshixc/blast-radius) | 改动范围护栏：多文件修改前先签 5 行变更契约，改后审计 git diff 并拦截或回滚越界修改 | JavaScript |
| [handoff-note](https://github.com/buguoshixc/handoff-note) | 一页式会话交接插件：压缩或重开会话前把决策、否决方案、已验证改动与下一步落盘到 `.agents/handoff.md` | JavaScript |
| [no-bloat](https://github.com/buguoshixc/no-bloat) | 极简工程约束插件：优先删代码与复用现有实现，拒绝单次抽象与未批准依赖并审计 diff | JavaScript |
| [jules-lifeboat](https://github.com/buguoshixc/jules-lifeboat) | 把 Google Jules CLI 本地导出迁移成 Antigravity 原生 `AGENTS.md`、规则与技能，并跑本地异步巡检与 Draft PR | JavaScript |
| [cn-office-flows](https://github.com/buguoshixc/cn-office-flows) | 中文办公标准化工作流插件包：GB/T 9704 公文排版、合同条款逐条比对、周报与 Excel 报销自动化 | Python |
| [agy-powertools-mods-auto-skill](https://github.com/buguoshixc/agy-powertools-mods-auto-skill) | Antigravity 2.0 / Agy Powertools 的零配置经验沉淀插件：本地捕获踩坑与修复循环、用户纠正和多步工作流，按 Rule → Skill → 本地 SQLite FTS5 记忆三层蒸馏；写入仓库文件前必须由用户确认 | JavaScript |

### 🔌 DeepSeek Harness 插件

| 项目 | 说明 | 语言 |
|---|---|---|
| [dsh-push](https://github.com/buguoshixc/dsh-push) | 推送通道：notify 工具、可合并重放的持久队列、去重、file sink 与 OneBot 11 | JavaScript |
| [dsh-discuss-mode](https://github.com/buguoshixc/dsh-discuss-mode) | 讨论模式：侧栏切换的设计对话，会动手的工具被拒，只有用户能结束 | JavaScript |
| [dsh-doctor](https://github.com/buguoshixc/dsh-doctor) | AI 代码医生：零依赖判定核心 + 诊断模式 preset + 苏格拉底式 skill（MIT） | Python |
| [dsh-thinking-effort](https://github.com/buguoshixc/dsh-thinking-effort) | 给第三方 OpenAI 兼容路由补上推理等级，让 composer 的选择器重新工作 | TypeScript |
| [dsh-notify](https://github.com/buguoshixc/dsh-notify) | 任务结束与待确认的桌面静默通知，前台回落到页面卡片 | JavaScript |
| [external-migration](https://github.com/buguoshixc/deepseek-harness-external-migration) | 把 Codex / Claude Code / Qcoder / OpenCode 的配置与历史会话迁进 DSH | JavaScript |

### 🧰 独立工具

| 项目 | 说明 | 语言 |
|---|---|---|
| [ai-deals-aggregator](https://github.com/buguoshixc/ai-deals-aggregator) | 聚合国内外 AI 的真实优惠；零构建静态站，Actions 每日两次采集校验后发 Pages | JavaScript |
| [gemini-info](https://github.com/buguoshixc/gemini-info) | 把 Gemini 4 的元素命名模型映射到整张 118 元素周期表，看清能力档位与思考预算；零构建静态页 | JavaScript |
| [vibe-check](https://github.com/buguoshixc/vibe-check) | 给不懂编程的人的 AI 代码质检员：独立评审 AI 写的代码和方案，按 Agent Skills 格式，不绑定产品 | Markdown |
| [wechat-cleaner](https://github.com/buguoshixc/wechat-cleaner) | 清理微信的重复下载文件 | Python |
| [ego-lite-bing-search](https://github.com/buguoshixc/ego-lite-bing-search) | ego lite（Chromium 156）的必应默认搜索扩展，纯本地、不申请权限 | JSON |

## 🔧 别人仓库里已合并的

`buguoshixc/*` 之外，一共 **43 个已合并的公开 PR，分布在 8 个仓库**。第三列写归属方 —— 只看仓库名判断不出来后面是公司、基金会，还是一个人。

| 仓库 | ★ | 归属方 | 我合并的 |
|---|---:|---|---:|
| [agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) | 6,777 | WhiteBr1ck — 个人项目 | **17** |
| [Study-Mate](https://github.com/Miaotofu01/Study-Mate) | 1,675 | Miaotofu01 — 个人项目 | **14** |
| [open-artifacts](https://github.com/openartifactsai/open-artifacts) | 1,678 | openartifactsai — 组织项目 | 4 |
| [dsh-ops](https://github.com/T-Auto/dsh-ops) | 6,402 | T-Auto — 个人项目 | 3 |
| [deer-flow](https://github.com/bytedance/deer-flow) | 86,576 | bytedance — 公司项目 | 2 |
| [agentscope](https://github.com/agentscope-ai/agentscope) | 37,683 | agentscope-ai — 组织项目 | 1 |
| [SCUT_CS](https://github.com/AlexBybye/SCUT_CS) | 165 | AlexBybye — 个人项目 | 1 |
| [dsh-os-suite](https://github.com/PerryLink/dsh-os-suite) | 4 | PerryLink — 个人项目 | 1 |

在 Study-Mate 里做的是笔记的高亮与侧注、阅读端受控输入、导出泄漏守卫、旧工作区共享记忆迁移与 YAML 折行解析，最近补了离线导出与 DSH 0.3 适配；在 open-artifacts 里做的是 CI 与 Node 22/24 下的时间竞态修复；在 agy-powertools 里做的是子代理的 Git worktree 隔离与 MCP 工具、更新与账号生命周期、Windows / Linux 兼容、SSH / WSL 远程链路与 Sidecar 界面修复；在 dsh-ops 里给 ops-ptc 预设补了指令文件候选、persona / compaction 覆盖并恢复官方核心行；在 deer-flow 里修了继承线程的已查看图片路径重绑定，以及 MCP 冷交接时对既有 reset 标记的处理；在 agentscope 里修了 RAG 解析合并 PPT 表格时跳过被覆盖的单元格。4★ 的 dsh-os-suite 也照列 —— 它同样是已合并的工作。

## 📄 全部仓库

<details>
<summary><b>21 个自建仓库 + 9 个 fork</b></summary>

自建：`mooncalc` · `agent-commander` · `agy-powertools-mods-auto-skill` · `plugin-xray` · `proof-gate` · `blast-radius` · `handoff-note` · `no-bloat` · `jules-lifeboat` · `cn-office-flows` · `dsh-push` · `dsh-notify` · `dsh-discuss-mode` · `dsh-thinking-effort` · `dsh-doctor` · `deepseek-harness-external-migration` · `ai-deals-aggregator` · `gemini-info` · `vibe-check` · `wechat-cleaner` · `ego-lite-bing-search`

Fork（只往上游提，不当作自己的作品）：`open-artifact` · `Study-Mate` · `dsh-os-suite` · `dsh-ops` · `SCUT_CS_temporary` · `agy-powertools` · `agentscope` · `deer-flow` · `Step-Code`

</details>

---

*每个数字怎么来的：`repos` / `stars` 取自 GitHub REST API（`/users/buguoshixc`、`/users/buguoshixc/repos`）；公开合并 PR 数取自 GitHub 贡献时间线（GraphQL `pullRequestContributions`），并逐仓核对 PR 的 `merged` 状态 —— Search API 会把 open-artifacts 的 4 个漏掉，不能只靠它；★ 为各仓库当前值。最后一次测量 **2026-12-17**。徽章只放能自动更新的字段，需要手工数的写成文字并带日期 —— 免得改了一处、忘了另一处。*
