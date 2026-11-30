<div align="center">

# 你好，我是 buguoshixc 👋

**给 DeepSeek Harness 写插件，也写一些自己用得上的工具。**

<sub>页面上的每个数字都标了测量日期；取数方式见页尾。</sub>

</div>

---

<p align="center">
<a href="https://github.com/buguoshixc?tab=repositories"><img alt="repos" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fbuguoshixc&query=%24.public_repos&label=repos&color=24292f"></a>
<a href="https://github.com/buguoshixc?tab=repositories"><img alt="stars" src="https://img.shields.io/github/stars/buguoshixc?affiliations=OWNER&label=stars&color=24292f"></a>
<a href="https://mooncakes.io/package/buguoshixc/mooncalc"><img alt="mooncakes" src="https://img.shields.io/badge/mooncakes-mooncalc%200.5.0-2f4a8a"></a>
<a href="https://github.com/buguoshixc/mooncalc"><img alt="last commit" src="https://img.shields.io/github/last-commit/buguoshixc/mooncalc?label=last%20commit&color=6e7781"></a>
</p>

> **[mooncalc](https://github.com/buguoshixc/mooncalc)** —— 用 MoonBit 写的 Excel 兼容公式引擎：**498 个函数**、**14,872 / 14,872 条真实 Excel 答案键全过**、native 与 wasm-gc 双后端，[mooncakes.io 0.5.0](https://mooncakes.io/package/buguoshixc/mooncalc) 已发布。目标不是「能算几个公式」，而是算得和 Excel 一样 —— 所以测试集不是自己造的用例。

三条线：**DeepSeek Harness 插件** —— 8 个自建仓库，覆盖推送、通知、讨论模式、推理等级、代码诊断、手机远程与消息导航；**MoonBit** —— 上面那个公式引擎；**顺手写的小工具** —— 清理微信重复下载、把各种格式转成 Markdown、每天自动采集 AI 优惠。

和 DeepSeek 没有隶属关系，这些插件都是个人项目。

## 📦 我在维护的东西

四种不同的东西，不是一张安装清单。

### 🧮 公式引擎

| 项目 | 说明 | 语言 |
|---|---|---|
| [mooncalc](https://github.com/buguoshixc/mooncalc) | Excel 兼容：498 个函数、14,872 条真实 Excel 答案键全过、native + wasm-gc 双后端；[mooncakes.io 0.5.0](https://mooncakes.io/package/buguoshixc/mooncalc) 已发布 | MoonBit |

### 🔌 DeepSeek Harness 插件

| 项目 | 说明 | 语言 |
|---|---|---|
| [dsh-mobile-remote](https://github.com/buguoshixc/dsh-mobile-remote) | 通过 Tailscale 从安卓手机操作桌面端 DSH：免手动拷 token 的配对、手机审批、带审计的设备吊销 | JavaScript |
| [dsh-push](https://github.com/buguoshixc/dsh-push) | 推送通道：notify 工具、可合并重放的持久队列、去重、file sink 与 OneBot 11 | JavaScript |
| [dsh-discuss-mode](https://github.com/buguoshixc/dsh-discuss-mode) | 讨论模式：侧栏切换的设计对话，会动手的工具被拒，只有用户能结束 | JavaScript |
| [dsh-doctor](https://github.com/buguoshixc/dsh-doctor) | AI 代码医生：零依赖判定核心 + 诊断模式 preset + 苏格拉底式 skill（MIT） | Python |
| [dsh-thinking-effort](https://github.com/buguoshixc/dsh-thinking-effort) | 给第三方 OpenAI 兼容路由补上推理等级，让 composer 的选择器重新工作 | TypeScript |
| [dsh-notify](https://github.com/buguoshixc/dsh-notify) | 任务结束与待确认的桌面静默通知，前台回落到页面卡片 | JavaScript |
| [dsh-user-message-navigator](https://github.com/buguoshixc/dsh-user-message-navigator) | Codex 风格的用户消息导航侧栏 | TypeScript |
| [external-migration](https://github.com/buguoshixc/deepseek-harness-external-migration) | 把 Codex / Claude Code / Qcoder / OpenCode 的配置与历史会话迁进 DSH | JavaScript |

### 🧰 独立工具

| 项目 | 说明 | 语言 |
|---|---|---|
| [ai-deals-aggregator](https://github.com/buguoshixc/ai-deals-aggregator) | 聚合国内外 AI 的真实优惠；零构建静态站，Actions 每日两次采集校验后发 Pages | JavaScript |
| [gemini-info](https://github.com/buguoshixc/gemini-info) | 把 Gemini 4 的元素命名模型映射到整张 118 元素周期表，看清能力档位与思考预算；零构建静态页 | JavaScript |
| [vibe-check](https://github.com/buguoshixc/vibe-check) | 给不懂编程的人的 AI 代码质检员：独立评审 AI 写的代码和方案，按 Agent Skills 格式，不绑定产品 | Markdown |
| [tomd](https://github.com/buguoshixc/tomd) | 多格式转 Markdown，附一份诚实的转换报告 | Python |
| [wechat-cleaner](https://github.com/buguoshixc/wechat-cleaner) | 清理微信的重复下载文件 | Python |
| [ego-lite-bing-search](https://github.com/buguoshixc/ego-lite-bing-search) | ego lite（Chromium 156）的必应默认搜索扩展，纯本地、不申请权限 | JavaScript |

## 🔧 别人仓库里已合并的

`buguoshixc/*` 之外，一共 **17 个已合并的 PR，分布在 5 个仓库**。第三列写归属方 —— 只看仓库名判断不出来后面是公司、基金会，还是一个人。

| 仓库 | ★ | 归属方 | 我合并的 |
|---|---:|---|---:|
| [Study-Mate](https://github.com/Miaotofu01/Study-Mate) | 1,579 | Miaotofu01 — 个人项目 | **10** |
| [open-artifact](https://github.com/JimLiu/open-artifact) | 831 | JimLiu — 个人项目 | **4** |
| [SCUT_CS](https://github.com/AlexBybye/SCUT_CS) | 146 | AlexBybye — 个人项目 | 1 |
| [dsh-os-suite](https://github.com/PerryLink/dsh-os-suite) | 4 | PerryLink — 个人项目 | 1 |
| [2026_AI_Curling_Competition](https://github.com/Qiu-Zi-Shan/2026_AI_Curling_Competition) | 0 | Qiu-Zi-Shan — 个人项目 | 1 |

在 Study-Mate 里做的是笔记的高亮与侧注、阅读端受控输入、导出泄漏守卫、旧工作区共享记忆迁移与 YAML 折行解析；在 open-artifact 里做的是 CI 与 Node 22/24 下的时间竞态修复。两个个位数★ 的也照列 —— 它们同样是已合并的工作。

## 📄 全部仓库

<details>
<summary><b>15 个自建仓库 + 5 个 fork</b></summary>

自建：`mooncalc` · `ai-deals-aggregator` · `gemini-info` · `vibe-check` · `dsh-mobile-remote` · `dsh-push` · `dsh-notify` · `dsh-discuss-mode` · `dsh-user-message-navigator` · `dsh-thinking-effort` · `dsh-doctor` · `deepseek-harness-external-migration` · `tomd` · `wechat-cleaner` · `ego-lite-bing-search`

Fork（只往上游提，不当作自己的作品）：`open-artifact` · `Study-Mate` · `dsh-os-suite` · `dsh-ops` · `SCUT_CS_temporary`

</details>

---

*每个数字怎么来的：`repos` / `stars` 取自 GitHub REST API（`/users/buguoshixc`、`/users/buguoshixc/repos`）；合并 PR 数取自 Search API（`is:pr is:merged author:buguoshixc -user:buguoshixc`）；★ 为各仓库当前值。最后一次测量 **2026-11-30**。徽章只放能自动更新的字段，需要手工数的写成文字并带日期 —— 免得改了一处、忘了另一处。*
