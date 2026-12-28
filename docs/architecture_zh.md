# Ponytail 架构与智能体适配指南

Ponytail 把编程规则写在 Markdown 里，由不同的智能体加载。要理解它在某个工具里如何生效，先看**规则从哪里来**，再看**宿主在什么时候把规则交给模型**。例如，Cursor 可以在会话开始时加入规则，OpenCode 可以在每轮请求时追加规则，只读取 `AGENTS.md` 的工具则始终使用同一份精简版。

本文以 [Ponytail 5.4.0](../package.json)（提交 `c018488`）为准。第一节根据仓库源码整理，后两节合译自 [Agent Portability](agent-portability.md) 和 [Cursor hooks](cursor-hooks.md)。原文中的客户端版本与实测日期均按原记录保留，涉及当前实现的补充以「源码注」标明。

- [项目架构](#项目架构) · [一次模式切换](#一次模式切换) · [配置与状态](#配置与状态)
- [智能体适配](#智能体适配) · [宿主对照表](#宿主对照表) · [技能清单](#技能清单)
- [Cursor 钩子](#cursor-钩子) · [接口约定](#接口约定) · [已知限制](#已知限制) · [验证记录](#验证记录)
- 另见[中文 README](../i18n/README.zh-CN.md) 和[安装指南](../INSTALL.md)。

## 项目架构

### 规则如何进入模型上下文

| 接入方式 | 规则来源 | 宿主如何加载 | 代表实现 |
|---|---|---|---|
| 常驻指令 | [AGENTS.md](../AGENTS.md) 及各工具的规则副本 | 打开项目或建立会话时读取，行为固定 | [Windsurf](../.windsurf/rules/ponytail.md)、[Copilot](../.github/copilot-instructions.md) |
| 按需技能 | [skills/](../skills/) 下的各份 `SKILL.md` | 宿主按任务选择技能，或由用户通过命令触发 | [命令模板](../commands/)、[OpenClaw 技能包](../.openclaw/skills/) |
| 生命周期钩子 | [主技能](../skills/ponytail/SKILL.md) 与 [Node.js 钩子](../hooks/) | 插件清单注册事件，脚本按级别筛选规则，再按宿主协议输出 | [Claude Code 与 Codex](../hooks/claude-codex-hooks.json)、[Cursor](../hooks/cursor-hooks.json)、[Qoder](../hooks/qoder-hooks.json) |
| 原生扩展 | 同一份主技能 | 扩展在宿主提供的回调中读取状态、构建上下文 | [OpenCode](../.opencode/plugins/ponytail.mjs)、[pi](../pi-extension/index.js)、[Hermes](../__init__.py) |

同一个宿主可以同时支持多种方式。以 Codex 为例，只复制 `AGENTS.md` 就能得到常驻规则。安装 [Codex 插件](../.codex-plugin/plugin.json) 后，宿主还可以发现七个技能，并通过钩子跟踪级别。手动放入项目的常驻规则独立生效，关闭钩子注入无法撤回它。

规则内容与传递协议分开维护。例如，同一份启动规则在 Claude Code 中可以直接写入标准输出，在 Codex 中要放入 `hookSpecificOutput.additionalContext`，在 [Copilot CLI](../hooks/copilot-hooks.json) 中则放入顶层 `additionalContext`。如果模式标记已改变，模型却没有收到规则，应先检查该宿主是否接受对应事件的输出。

### 一次模式切换

以安装了插件的 Codex 为例，假设默认级别为 `full`，用户在会话中输入 `/ponytail lite`。

| 时点 | 执行路径 | 结果 |
|---|---|---|
| 新会话开始 | `SessionStart` → [ponytail-activate.js](../hooks/ponytail-activate.js) | 读取默认级别，写入当前状态，输出 `full` 规则。可选的[代码库概览](../hooks/ponytail-map.js)列出已有定义，生成超过 3 秒就跳过，规则照常发送。 |
| 提交切换命令 | `UserPromptSubmit` → [ponytail-mode-tracker.js](../hooks/ponytail-mode-tracker.js) | 识别 `lite`，更新当前状态，不修改默认级别。 |
| 生成新规则 | [ponytail-instructions.js](../hooks/ponytail-instructions.js) → `getPonytailInstructions('lite')` | 去掉主技能的 YAML 元数据，保留通用规则和 `lite` 对应的表格行、示例。主技能无法读取时使用内置精简规则。 |
| 交给模型 | [ponytail-runtime.js](../hooks/ponytail-runtime.js) → `writeHookOutput` | 将 `PONYTAIL MODE CHANGED — level: lite` 和新规则写入 `hookSpecificOutput.additionalContext`。后续普通提示不会重复触发切换。 |
| 会话压缩 | `SessionStart` 再次触发，`source` 为 `compact` | 从当前状态恢复 `lite`。如果之前已经关闭，则保持关闭。 |

[子智能体钩子](../hooks/ponytail-subagent.js)单独读取当前级别。以 Claude Code 为例，父会话的启动上下文不会自动传给子智能体，因此在 `SubagentStart` 再注入一次。可以用 `PONYTAIL_SUBAGENT_MATCHER` 按 `agent_type` 筛选。只有明确不匹配才跳过，正则无效、超时或类型缺失时仍会注入。各宿主能否接收这段输出取决于各自的事件协议。

### 配置与状态

[配置模块](../hooks/ponytail-config.js)按优先级读取有效的 `PONYTAIL_DEFAULT_MODE`、`config.json` 中的 `defaultMode`，最后回退到 `full`。配置文件优先位于 `$XDG_CONFIG_HOME/ponytail/config.json`，否则 macOS 和 Linux 使用 `~/.config/ponytail/config.json`，Windows 使用 `%APPDATA%\ponytail\config.json`。

- `/ponytail lite` 按要求实现，另用一句话指出更简单的选择。`full` 默认选择能完整解决问题的最小改动。`ultra` 还会先质疑缺乏需求依据的部分。`off` 关闭模式。
- `/ponytail default ultra` 在共享钩子中只修改以后会话的默认值。若环境变量仍指定 `full`，新会话依然使用 `full`。写入时保留其他配置项，通过临时文件替换原文件，遇到无效配置会拒绝覆盖。
- `/ponytail-review` 是一次性审查任务，不会把后续对话切换到审查模式。`review` 也不能设为默认级别。

**当前级别保存在哪里，取决于适配器。**

| 适配器 | 保存和恢复方式 |
|---|---|
| 共享 Node.js 钩子 | 有 `CLAUDE_PROJECT_DIR` 时，使用宿主状态目录下的 `ponytail-modes/<项目路径摘要>`，同时维护 `.ponytail-active` 供状态栏等读取。没有项目目录时读共享标记。同一项目的多个会话可能相互影响。 |
| OpenCode | 在 `$XDG_CONFIG_HOME/opencode/` 或 `~/.config/opencode/` 的 `.ponytail-active` 中保存级别，包括 `off`。V1 与 V2 共用此文件。 |
| pi | 把 `ponytail-mode` 条目写进会话历史，恢复时从后向前查找最近一条有效记录，在 `before_agent_start` 追加指令。 |
| Hermes | Python 插件在内存中保留当前级别。`pre_llm_call` 检查历史中的 `api_content`，仅在模式变化或历史中缺少所需指令时补充上下文。 |

### 信息栏、分发与测试

[Claude Code 插件清单](../.claude-plugin/plugin.json)还会加载[信息栏模块](../hooks/band/register.tsx)。它汇总费用、token、耗时、代码复用和测试结果，默认将有用量或费用的任务按项目写入 `~/.config/ponytail/band/` 下的 CSV，再由[看板](../hooks/band/board.ts)生成本地 HTML。配置 `webhookUrl` 后可向指定地址发送任务数据，默认不发送任务名称。`/ponytail band` 控制显示，`ledger` 和 `webhookUrl` 分别控制记录与发送。

维护时，先区分要改动的内容。

| 目的 | 从哪里入手 | 如何核对 |
|---|---|---|
| 修改编程规则 | 主技能、`AGENTS.md` 和各宿主副本 | [规则检查脚本](../scripts/check-rule-copies.js)逐份比对精简版，并检查主技能和精简版中的关键语句。规则变更还须按[贡献指南](../.github/CONTRIBUTING.md)比较基线、主分支和修改版。 |
| 修改技能正文 | 编辑 `skills/` 中的源文件，再运行 `node scripts/build-openclaw-skills.js` | [生成脚本](../scripts/build-openclaw-skills.js)重写元数据，保留正文。[同步测试](../tests/openclaw-skills.test.js)检查生成副本是否过期。 |
| 排查宿主差异 | 先查插件清单和事件映射，再查适配器的输出格式 | [主测试集](../tests/)与 [pi 测试](../pi-extension/test/)覆盖命令、配置、钩子与安装逻辑。[基准测试](../benchmarks/agentic/README.md)另行评估模型完成真实任务的表现。 |

[持续集成](../.github/workflows/test.yml)使用 Node.js 22 和 Python 3.12，CSV 正确性检查依赖 pandas。在仓库根目录可运行以下检查。

```bash
node scripts/check-rule-copies.js
node scripts/check-versions.js
npm test
python3 benchmarks/agentic/run.py --selftest
```

## 智能体适配

[英文原文](agent-portability.md) · Ponytail 将同一套技能分发给多种智能体。`skills/` 定义核心行为，各宿主的适配文件负责让智能体加载这些行为。

### 宿主对照表

下表中的「仅指令」表示宿主读取常驻规则，没有通过这种方式提供持续的级别切换。部分宿主还能单独安装技能。文件路径相对于仓库根目录，用户目录和安装目标另有标注。

| 宿主 | 相关文件 | 加载方式与限制 |
|---|---|---|
| Claude Code | `.claude-plugin/plugin.json`、`commands/`、`hooks/claude-codex-hooks.json`、`hooks/` | 完整插件支持会话启动时激活、跟踪级别、执行命令和显示状态栏。 |
| Codex | `.codex-plugin/plugin.json`、`hooks/claude-codex-hooks.json`、`hooks/`、`skills/` | 插件使用同一套技能，通过生命周期钩子激活并跟踪模式。 |
| Devin CLI | `.devin-plugin/plugin.json`、`skills/` | 运行 `devin plugins install DietrichGebert/ponytail` 安装插件。技能可通过 `/ponytail:ponytail`、`/ponytail:ponytail-review` 等命令调用。 |
| CodeBuddy | `.claude-plugin/plugin.json`、`.claude-plugin/marketplace.json`、`hooks/claude-codex-hooks.json`、`hooks/`、`skills/` | 没有 `.codebuddy-plugin/` 时，CodeBuddy Code 读取 Claude 格式的清单，并展开钩子命令中的 `${CLAUDE_PLUGIN_ROOT}`。依次运行 `/plugin marketplace add DietrichGebert/ponytail` 和 `/plugin install ponytail@ponytail` 即可直接安装。钩子通过 `CODEBUDDY_PLUGIN_ROOT` 识别宿主，模式标记放在 `$CODEBUDDY_CONFIG_DIR` 或 `~/.codebuddy`，以 `hookSpecificOutput` JSON 响应。宿主会丢弃 `SubagentStart` 的输出，子智能体无法收到规则。原文验证版本为 CodeBuddy CLI 2.161.2。 |
| Grok Build | 根目录的 `plugin.json`、`.grok-plugin/marketplace.json`、`skills/`、`commands/` | 运行 `grok plugin install DietrichGebert/ponytail --trust` 后启用。Grok 能根据编程任务的技能描述自动调用，也可用 `/ponytail` 显式激活。被动钩子的输出无法注入指令，因此未使用生命周期钩子。 |
| Goose | `plugin.json`、`skills/`、`AGENTS.md` | `goose plugin install https://github.com/DietrichGebert/ponytail.git` 将仓库克隆到 `~/.agents/plugins/ponytail/`，以 `ponytail:<skill>` 导入技能。常驻指令来自 Git 根目录到工作目录沿途的 `AGENTS.md` 及 `~/.agents/AGENTS.md`，另读取 `~/.config/goose/` 下的 `.goosehints`。无生命周期钩子，级别不持久化。原文验证版本为 Goose 1.53.0。 |
| Muse Code (Meta) | `AGENTS.md`、`skills/` | 工作区受信任后，Muse 读取项目中的 `AGENTS.md` 或 `CLAUDE.md`。所有项目都会读取 `~/.config/muse/AGENTS.md`。可将 `skills/` 下的目录复制到 `~/.agents/skills/`，或逐个运行 `muse skills install ./skills/<name> --scope user`。仅指令，无级别切换或钩子。原文验证版本为 Muse Code 1.4.2。 |
| OpenCode | `.opencode/plugins/ponytail.mjs`、`.opencode/command/`、`hooks/`、`skills/` | 服务端插件通过 `experimental.chat.system.transform` 每轮注入规则，保存 `/ponytail` 切换结果，复用共享指令构建器。运行 `opencode plugin add @dietrichgebert/ponytail` 全局安装，由 OpenCode 写入 `plugins`，也可在项目 `opencode.json` 的 `plugins` 数组中声明。版本差异见表后源码注。 |
| Kilo Code | `.opencode/plugins/ponytail.mjs`（npm 包）、`AGENTS.md` | 基于 OpenCode，直接复用同一插件。在项目的 `kilo.jsonc` 或全局 `~/.config/kilo/kilo.jsonc` 中加入 `{ "plugin": ["@dietrichgebert/ponytail"] }` 即可每轮注入规则、保持级别并注册 `/ponytail-review` 等命令。未装插件时仍从项目根目录的 `AGENTS.md` 或全局 `~/.config/kilo/AGENTS.md` 读取常驻指令。原文使用 Kilo CLI 7.8.3 验证，其核心与 VS Code 扩展共用。 |
| pi | `pi-extension/`、`skills/`、`hooks/` | 通过扩展包注册 `/ponytail` 系列命令，并在每轮使用共享指令构建器注入规则。 |
| Oh My Pi (omp) | `.claude-plugin/marketplace.json`、`pi-extension/`、`skills/` | 通过插件市场安装。omp 读取 `package.json` 的 `pi` 字段，直接运行 pi 扩展。原文在 omp 18.6.1 确认每轮都能收到规则，并能列出技能。 |
| Kimi Code | `.kimi-plugin/plugin.json`、`AGENTS.md`、`skills/` | 原生插件通过 `systemPromptPath` 在每轮将 `AGENTS.md` 加入系统提示词，技能也作为斜杠命令使用，无钩子。原文用 Kimi Code 2.1.1 经 ACP 确认系统提示词包含规则，`/ponytail-review staged` 能将目标传给审查技能。 |
| Hermes Agent | `plugin.yaml`、`__init__.py`、`skills/` | 原生插件通过 `pre_llm_call` 注入当前模式，将网关收到的 `/ponytail-*` 技能命令改写成智能体提示词，注册 `/ponytail` 用于切换模式，并以 `ponytail:<skill>` 暴露内置技能。 |
| OpenClaw | `.openclaw/skills/`、`skills/` | 用 `clawhub install ponytail` 从 ClawHub 安装主技能，其他技能同样按名称安装。运行 `node scripts/build-openclaw-skills.js` 从 `skills/` 生成 `.openclaw/skills/`。 |
| Gemini CLI | `gemini-extension.json`、`AGENTS.md`、`commands/`、`skills/` | 扩展清单将 `contextFileName` 指向 `AGENTS.md` 以提供常驻规则，Gemini CLI 自动发现 `commands/*.toml` 和 `skills/`。Claude/Codex 的钩子映射避开了 Gemini 自动加载的 `hooks/hooks.json` 路径。 |
| Qwen Code | `gemini-extension.json`、`AGENTS.md`、`commands/`、`skills/` | 运行 `qwen extensions install DietrichGebert/ponytail:ponytail`，通过 Gemini CLI 兼容机制安装。`AGENTS.md` 成为常驻上下文，迁移 `/ponytail` 系列命令并注册技能。未使用 Claude/Codex 生命周期钩子，级别不持久化。原文验证版本为 Qwen Code 0.24.7 与 Ponytail 4.11.0，要求 Ponytail 至少为 4.11.0，见 #1021。 |
| Cursor | `hooks/cursor-hooks.json`、`scripts/cursor-hooks.js`、`hooks/`、`.cursor/rules/ponytail.mdc` | 运行 `node scripts/cursor-hooks.js install`，将 `sessionStart` 和 `beforeSubmitPrompt` 合并到 `~/.cursor/hooks.json`，加 `--project` 则写入 `.cursor/hooks.json`。其他钩子保留。两者通过 `additional_context` 分别发送默认规则和切换后的规则。无法向子智能体注入，云端智能体也不触发 `sessionStart`。工作区有常驻规则时，钩子会让位。详见 [Cursor 钩子](#cursor-钩子)。 |
| Windsurf | `.windsurf/rules/ponytail.md` | 以项目规则加载。 |
| Cline（扩展和 CLI） | `.clinerules/ponytail.md`、`skills/`、`AGENTS.md` | 将 `.clinerules/ponytail.md` 复制到项目的 `.clinerules/`，全局使用则放到 `~/.cline/rules/` 或 `~/Documents/Cline/Rules/`。Cline 还读取项目根目录的 `AGENTS.md`。运行 `cline skill add DietrichGebert/ponytail` 将技能装入 `.agents/skills/`。仅指令，无级别切换或钩子。原文使用 Cline CLI 3.0.68 验证了规则和技能。 |
| GitHub Copilot | `.github/copilot-instructions.md` | 通过仓库指令文件加载。 |
| GitHub Copilot CLI | `.github/plugin/`、`AGENTS.md`、`.github/copilot-instructions.md`、`~/.copilot/copilot-instructions.md` | 支持插件，依次运行 `copilot plugin marketplace add DietrichGebert/ponytail` 和 `copilot plugin install ponytail@ponytail`。也可从项目的 `AGENTS.md` 或 `.github/copilot-instructions.md` 加载，或全局读取 `~/.copilot/copilot-instructions.md`。这些纯指令方式没有级别切换或钩子。 |
| Antigravity (IDE) | `AGENTS.md` | 将仓库根目录的 `AGENTS.md` 作为常驻规则，类似 `.cursorrules` 或 `CLAUDE.md`。工作区规则也可以放在 `.agents/rules/`。仅指令。 |
| Antigravity CLI | `plugin.json`、`skills/`、`commands/`、`AGENTS.md` | 运行 `agy plugin install https://github.com/DietrichGebert/ponytail` 安装技能。宿主还会把 `commands/` 转为技能，可用斜杠命令调用。无生命周期钩子，级别不持久化。常驻规则由项目中的 `AGENTS.md` 提供。原文使用 Antigravity CLI 1.3.3 验证安装。 |
| CodeWhale | `AGENTS.md` | 从仓库根目录读取 `AGENTS.md` 作为项目指令，备用文件为 `CLAUDE.md` 和 `.claude/instructions.md`。仅指令。 |
| VS Code + Codex 扩展 | `AGENTS.md` | Codex 扩展读取仓库根目录的 `AGENTS.md` 或全局 `~/.codex/AGENTS.md`。这种方式仅加载指令，完整插件支持的级别和钩子见上方 Codex 行。 |
| JetBrains Junie | `AGENTS.md` | 在 Settings → Tools → Junie → Project Settings → Guidelines Path 中手动指向 `AGENTS.md`。Junie 尚不会自动读取它，旧路径为 `.junie/guidelines.md`。仅指令。 |
| Amp (Sourcegraph) | `AGENTS.md` | 从工作目录沿父目录一直到 `$HOME` 读取 `AGENTS.md`，还读取 `~/.config/amp/AGENTS.md` 等全局配置。备用文件为 `AGENT.md` 和 `CLAUDE.md`。仅指令。 |
| Factory Droid | `AGENTS.md`、`skills/` | 从工作目录向上直到 Git 根目录读取 `AGENTS.md`，也检查沿途的 `.factory/`、`.agents/` 和全局 `~/.factory/AGENTS.md`。将技能目录复制到 `.factory/skills/` 或 `~/.factory/skills/` 即可加载审查、审计等 `SKILL.md`。仅指令，无级别切换或钩子。 |
| Command Code | `skills/`、`AGENTS.md` | 运行 `cmd skills add https://github.com/DietrichGebert/ponytail` 安装到 `.commandcode/skills/`，加 `--global` 则使用 `~/.commandcode/skills/`。也会自动发现 `.agents/skills/`。每次会话读取 `AGENTS.md` 作为项目记忆。仅指令，无级别切换或钩子。 |
| Freebuff CLI | `AGENTS.md`、`skills/` | 每次会话都加载项目根目录的 `AGENTS.md`，没有时使用 `CLAUDE.md`。全局读取 `~/.agents.md`。将技能目录复制到项目的 `.agents/skills/`、`.claude/skills/` 或全局的 `~/.agents/skills/`、`~/.claude/skills/` 即可使用审查、审计等技能。仅指令，无级别切换或钩子。 |
| DeepSeek Harness (dsh) | `AGENTS.md`、`skills/` | 每次会话的首次请求会加载项目根目录至工作目录沿途的 `AGENTS.md` 或 `CLAUDE.md`，以及全局 `~/.dsh/AGENTS.md`（目录由 `$DSH_HOME` 指定）。将技能目录复制到 `~/.agents/skills/` 以加载审查、审计等技能。仅指令，无级别切换或钩子。原文验证版本为 dsh 0.2.0-rc.2。 |
| Jules (Google) | `AGENTS.md` | 自动读取仓库根目录的 `AGENTS.md`。仅指令。 |
| Kiro | `.kiro/steering/ponytail.md` | 作为引导规则（steering rule）加载，可复制到全局目录或项目中。 |
| Qoder | `.qoder/rules/ponytail.md`、`.qoder-plugin/plugin.json`、`hooks/qoder-hooks.json`、`skills/`、`AGENTS.md` | 自动将 `AGENTS.md` 作为常驻上下文，`.qoder/rules/ponytail.md` 提供项目规则。插件清单指向 `skills/`，可用 `/ponytail`、`/ponytail-review` 等命令调用。完整插件通过 `UserPromptSubmit` 激活并注入规则，再通过匹配 `task\|Task` 的 `PreToolUse` 向子智能体注入规则。仅使用仓库根目录的 `AGENTS.md` 无须配置。 |
| Zed | `AGENTS.md` | Agent Panel 默认将工作树根目录的 `AGENTS.md` 作为规则文件之一自动加载。仅指令。 |
| 其他智能体 | `AGENTS.md` 或 `skills/*/SKILL.md` | 复制精简规则文件，或直接加载技能文件。 |

> **源码注**　[OpenCode 插件](../.opencode/plugins/ponytail.mjs)同时支持两套 API。表中的 `experimental.chat.system.transform` 属于 V1。V2 通过 `setup` 注册 `context` 和 `compaction` 回调，分别处理正常请求和上下文压缩。npm 入口指向 `ponytail.mjs`，本地自动发现入口为 [index.js](../.opencode/plugins/index.js)。配置键和路径示例见[安装指南](../INSTALL.md#opencode)。
>
> **源码注**　英文原文曾写 OpenClaw 另有五项技能。当前[生成脚本](../scripts/build-openclaw-skills.js)列出主技能和六项辅助技能，共七项。

### 适配原则

让适配器只负责连接宿主。宿主支持技能或钩子时，优先引用已有的 `skills/` 和 `hooks/` 文件。宿主只支持项目指令时，保持规则副本与 `AGENTS.md` 一致。

### 技能清单

| 文件 | 用途 |
|---|---|
| [ponytail](../skills/ponytail/SKILL.md) | 启用「懒人资深开发者」模式，用最少的新代码完整解决问题。 |
| [ponytail-review](../skills/ponytail-review/SKILL.md) | 审查一次代码变更（diff）的质量。 |
| [ponytail-audit](../skills/ponytail-audit/SKILL.md) | 审计整个仓库的代码质量。 |
| [ponytail-debt](../skills/ponytail-debt/SKILL.md) | 汇总 `shortcut:` 注释，整理成可跟踪的技术债清单。 |
| [ponytail-gain](../skills/ponytail-gain/SKILL.md) | 展示基准测试中实测的代码量、成本和速度变化。 |
| [ponytail-help](../skills/ponytail-help/SKILL.md) | 快速查阅模式、技能和命令。 |
| [ponytail-task-to-pr](../skills/ponytail-task-to-pr/SKILL.md) | 从任务生成 GitHub PR，逐轮审查并处理意见。最多审查 10 轮，最后由用户合并。 |

不支持技能的智能体可直接使用 [AGENTS.md](../AGENTS.md) 中的精简常驻指令。

## Cursor 钩子

[英文原文](cursor-hooks.md) · Cursor 通过 `hooks.json` 提供原生钩子支持（#817）。适配器复用共享脚本，专门为 Cursor 编写的部分主要是钩子模板、安装脚本和运行时中的输出分支。

| 文件 | 职责 |
|---|---|
| [hooks/cursor-hooks.json](../hooks/cursor-hooks.json) | 定义 `sessionStart` 和 `beforeSubmitPrompt`，用 `PONYTAIL_DIR` 占位。 |
| [scripts/cursor-hooks.js](../scripts/cursor-hooks.js) | 处理 `install` 和 `uninstall`，将条目合并到用户级或项目级配置。 |
| [hooks/ponytail-activate.js](../hooks/ponytail-activate.js) | 在 `sessionStart` 注入默认级别的规则。 |
| [hooks/ponytail-mode-tracker.js](../hooks/ponytail-mode-tracker.js) | 在 `beforeSubmitPrompt` 识别 `/ponytail` 命令并注入新级别的规则。 |
| [hooks/ponytail-runtime.js](../hooks/ponytail-runtime.js) | 通过 `CURSOR_VERSION` 识别 Cursor，维护各项目的模式和共享兼容标记，输出 Cursor 接受的 JSON。 |

### 安装与卸载

克隆后在仓库的上一级目录执行。两种安装范围按需选一种。项目级安装以执行命令时的当前目录为准。

```bash
git clone https://github.com/DietrichGebert/ponytail
node ponytail/scripts/cursor-hooks.js install            # 所有项目，写入 ~/.cursor/hooks.json
node ponytail/scripts/cursor-hooks.js install --project  # 仅当前项目，写入 <cwd>/.cursor/hooks.json
```

若要移除钩子，按安装时的范围执行卸载命令。卸载项目级配置时也要加 `--project`。

```bash
node ponytail/scripts/cursor-hooks.js uninstall
```

安装脚本会按以下方式处理已有配置。

- 若目标文件已存在，保留其他钩子。凡是 `command` 运行 `hooks/ponytail-*.js` 的条目都视为 Ponytail 钩子。重新安装会替换旧条目，多次运行不会重复添加。
- 将 `PONYTAIL_DIR` 替换为本地仓库的绝对路径，并统一使用正斜杠，使同一命令可以在 cmd、PowerShell 和 bash 中运行。若路径包含不允许的 shell 特殊字符，脚本会拒绝安装。可移动仓库，或手工复制模板并按所用 shell 的规则引用路径。
- 如果 `hooks.json` 不是合法的 JSON，脚本会报错并保留原文件。
- `uninstall` 仅移除 Ponytail 条目。如果没有其他配置，则删除该文件。在仓库根目录运行 `node scripts/uninstall.js` 也会清理用户级钩子和 `~/.cursor/.ponytail-active`。

> **源码注**　[通用卸载脚本](../scripts/uninstall.js)还会清理 Ponytail 共享配置和其他宿主的部分状态。只想移除 Cursor 钩子时，请用上面的 `cursor-hooks.js uninstall`。

Cursor 会监听 `hooks.json` 并在保存时重新加载。安装后请新建对话。Cursor 的 `PATH` 必须能找到 `node`。在 Customize 下的 Hooks 标签页和 Hooks 输出通道里可查看每次执行和解析错误。

### 接口约定

原作者于 2026-09-14 查阅了 [Cursor 钩子文档](https://cursor.com/docs/hooks)，并直接阅读了 Windows 版 Cursor 3.20.17 的钩子执行器和响应校验代码。下表中的「文档」指当时的公开说明，「客户端」指该版本的实现。

| 事件 | Ponytail 使用的字段 | 传递方式 | 依据 |
|---|---|---|---|
| `sessionStart` | 输出 `additional_context` | 保存到会话中，随会话内每次请求作为系统上下文发送。 | 文档列出该字段。客户端将其存为编辑器的 `hooksAdditionalContext`，每次发请求时附带。 |
| `beforeSubmitPrompt` | 输入 `prompt`，输出 `continue: true` 与 `additional_context` | 包装为本轮系统提醒。最多 10,000 个字符可直接内嵌，超过后写入文件并提示智能体读取，超过 1,000,000 个字符则丢弃。 | 文档仅列出 `continue` 和 `user_message`。该版本的客户端还接受并注入 `additional_context`，此行为可能随版本变化。 |
| `subagentStart` | 未注册 | 无 | 文档和客户端仅允许输出 `permission` 和 `user_message`。客户端 protobuf 中存在未使用的 `additional_context` 字段，钩子执行路径不会填充它。 |
| `preToolUse`、`postToolUse` | 未注册 | 两者都支持 `additional_context`，但使用它们会在每次工具调用时额外启动进程。`beforeSubmitPrompt` 已能处理模式切换。 | 文档。 |

**输出约定**

- Cursor 按 JSON 解析标准输出。空输出表示没有要补充的内容。直接输出普通文本会被记录为解析错误并忽略。因此钩子只会输出一个 JSON 对象，或在默认关闭、普通提示等情况下保持静默。
- `beforeSubmitPrompt` 只有在 `continue` 为 `false` 时才会显示 `user_message`，Ponytail 不设置该字段，用户从模型的回复中获得确认。
- 钩子以退出码 0 结束。Cursor 将退出码 2 视为阻止操作，其他非零退出码则允许继续。Ponytail 不主动阻止操作。

**运行环境（Cursor 3.20.17）**

每个钩子进程都会得到 `CURSOR_VERSION`、`CURSOR_PROJECT_DIR` 及后者的别名 `CLAUDE_PROJECT_DIR`。原作者只在创建钩子环境时发现对 `CURSOR_VERSION` 的赋值，Cursor 内置终端不会继承它。Ponytail 通过这个变量识别宿主，并在 `~/.cursor/` 下保存状态。

Windows 上，Cursor 先将输入写入临时文件，再通过 `powershell -NoProfile -NonInteractive -ExecutionPolicy Bypass` 执行以下命令。钩子仍从标准输入读取 JSON。macOS 和 Linux 直接通过管道传递。

```powershell
Get-Content -LiteralPath <file> -Raw | & { $input | <command> }
```

Cursor 也可以运行 Claude 格式插件声明的钩子。此时 `CLAUDE_PLUGIN_ROOT` 和 `CURSOR_VERSION` 同时存在，运行时优先使用 Cursor 的输出格式。原作者未实测这种安装方式。

### 命令行为

| 场景 | 状态和模型收到的内容 |
|---|---|
| 新建对话 | `sessionStart` 按环境变量、配置文件、`full` 的顺序确定默认级别，写入标记，注入 `PONYTAIL MODE ACTIVE — level: <level>` 和筛选后的规则。默认值为 `off` 时不保留标记，也不输出。 |
| 发送 `/ponytail lite`、`/ponytail full` 或 `/ponytail ultra` | 更新标记。本轮收到 `PONYTAIL MODE CHANGED — level: <level>` 和相应规则。原文记录约 5,300 个字符，低于内嵌上限。 |
| 发送 `/ponytail off`，或单独发送 `stop ponytail`、`normal mode` | 移除标记。本轮收到 `PONYTAIL MODE OFF`。启动时注入的规则仍在会话的系统上下文中，模型依据本轮通知停止应用它，与 Claude Code 相同。 |
| 已启用时单独发送 `/ponytail` | 报告 `PONYTAIL MODE ACTIVE — level: <level>`，保持当前级别。 |
| 发送 `/ponytail default <level>` | 将默认级别保存到 `config.json`，当前级别不变。 |
| 其他普通消息 | 钩子无输出。 |

用普通消息发送切换命令即可。Cursor 本身没有用于加载这份技能正文的内置 `/ponytail` 命令，因此钩子会附带正文。脚本还识别 `@ponytail` 和 `$ponytail`，不过输入 `@` 会打开 Cursor 的上下文选择器。若 `~/.cursor/skills` 下也安装了 Ponytail 技能，Cursor 会将 `/ponytail lite` 视为手动附加技能，并把未经筛选的完整正文一起放入消息。钩子仍能收到原始命令并跟踪级别。

> **源码注**　当前[模式跟踪脚本](../hooks/ponytail-mode-tracker.js)在关闭时收到单独的 `/ponytail` 会重新启用默认级别。如果默认值也是 `off`，则启用 `full`。原文中的字符数是历史测量值，实际长度随技能正文而变。

### 与常驻规则共存

`.cursor/rules/ponytail.mdc` 会在每次提示前提供精简规则。钩子无法移除常驻规则，`off` 因而无法关闭它，`lite` 和 `ultra` 也可能与之冲突。工作区存在该文件时，Ponytail 采用以下行为。

- 默认启用时，`sessionStart` 仅发送一行说明，保留现有模式标记。
- `/ponytail ...`、`stop ponytail` 和 `normal mode` 都返回同一条说明，不修改模式。

脚本只检查第一个工作区根目录，优先取 `CURSOR_PROJECT_DIR`，否则取当前工作目录。若要让钩子管理级别，需移除该常驻规则。团队若为未安装钩子的成员保留此规则，所有成员都会使用它规定的固定行为。

### 已知限制

- **子智能体**无法通过这些钩子收到规则。`subagentStart` 只能允许或拒绝，借助 `preToolUse` 的 `updated_input` 改写 `Task` 则需要猜测未公开的子智能体提示词结构。`PONYTAIL_SUBAGENT_MATCHER` 在 Cursor 中无效。
- **云端智能体**不触发 `sessionStart`，因此没有启动注入。项目级 `beforeSubmitPrompt` 仍会运行，可用 `/ponytail <level>` 设置后续对话使用的级别。
- **启动时序**可能影响首条消息。`sessionStart` 异步执行，新对话建立后立刻发送的消息可能早于上下文就绪。
- **Windows 延迟**主要来自启动 PowerShell。原作者在 3.20.17 上测得每次约 1.05 至 1.3 秒。每次提交都会等待 `beforeSubmitPrompt` 完成。macOS 和 Linux 直接启动命令，主要开销是启动 Node.js。
- **状态共享**以项目为单位。有 `CLAUDE_PROJECT_DIR` 时，标记位于 `~/.cursor/ponytail-modes/<sha256(normalized project dir)>`。同一项目中的对话共享标记，不同项目相互独立。无项目目录时使用 `~/.cursor/.ponytail-active`。这个共享文件也作为兼容和状态栏镜像，跟随最后一次模式变更。
- **版本兼容**取决于 `beforeSubmitPrompt` 能否传递 `additional_context`。原作者查阅的文档未列出此字段。如果后续客户端不再支持它，切换命令仍会更新标记，模型却收不到新规则，只剩启动注入。

### 验证记录

以下是英文原文保留的测试方法和历史结果。

#### 自动化兼容性检查

运行 `node --test tests/cursor-hooks.test.js`。[测试文件](../tests/cursor-hooks.test.js)模拟 Cursor 的输入并断言输出，覆盖模板格式、`sessionStart` JSON、标记路径、`off`、Claude 插件环境、`beforeSubmitPrompt` 的命令形式、普通消息静默、从 `CURSOR_PROJECT_DIR` 或工作目录检测常驻规则，以及安装时的合并、重复执行、项目范围、文件删除和拒绝写入损坏配置。[卸载测试](../tests/uninstall.test.js)覆盖通用卸载脚本。

#### 客户端源码核对

2026-09-14，原作者检查了 Windows 版 Cursor 3.20.17 的响应校验器，确认 `sessionStart` 接收 `env` 和 `additional_context`，`beforeSubmitPrompt` 接收 `continue`、`user_message` 和 `additional_context`，`subagentStart` 只接收 `permission` 与 `user_message`。还核对了启动上下文的会话级保存方式、提交时插入系统提醒的路径及 10,000 字符内嵌上限、PowerShell 包装命令和钩子环境变量。

#### 真实会话验证

原作者于 2026-09-14 使用 Windows 11、Cursor 3.20.17、用户级钩子和模型 `gpt-5.6-sol-high` 实测。钩子日志只能证明脚本执行过。为了确认模型收到了内容，原测试还要求模型复述注入的标题行。

1. 在仓库根目录执行 `node scripts/cursor-hooks.js install`，确认目标工作区没有 `.cursor/rules/ponytail.mdc`，新建 Agent 对话。
2. 请模型复述收到的 Ponytail 上下文第一行。预期为 `PONYTAIL MODE ACTIVE — level: full` 或设置的默认级别。
3. 发送 `/ponytail lite`，再请模型复述最近一次 Ponytail 上下文的第一行。预期为 `PONYTAIL MODE CHANGED — level: lite`。用 `ultra` 重复验证。
4. 发送 `/ponytail off`，再次提出同一问题。预期为 `PONYTAIL MODE OFF`。
5. 请智能体启动一个 Explore 子智能体，只让它复述上下文中的 Ponytail 指令，若没有则说明没有。预期它收不到规则。若它能复述，应重新核对 Cursor 是否开始转发上下文。
6. 把 `.cursor/rules/ponytail.mdc` 复制到工作区，新建对话，重复步骤 2。预期说明以 `PONYTAIL: the always-on Cursor rule` 开头。

| 步骤 | 历史结果 | 观测记录 |
|---|---|---|
| 2 · 启动注入 | 通过 | 日志显示已合并 `sessionStart` 响应并写入标记。模型确认钩子以 `full` 启用，并准确说出注入内容中 Persistence 一节的关闭短语。 |
| 3 · 切换级别 | 通过（记录详述 `lite`） | Cursor 将原始 `/ponytail lite` 传给钩子，合并 `continue: true` 与 `additional_context`，标记变为 `lite`。模型复述了仅存在于钩子输出中的 `PONYTAIL MODE CHANGED — level: lite`。同时安装的技能正文以 `# Ponytail` 开头。随后面对日期选择器需求，模型按要求实现封装，并用一句话指出更简便的选项。 |
| 4 · 关闭 | 通过 | Cursor 传入 `/ponytail off`，日志显示本轮已合并 `PONYTAIL MODE OFF`，标记文件被移除。模型确认模式已关闭，并准确复述了该标题。 |
| 5 · 子智能体 | 未执行 | 模型拒绝为了提取隐藏指令而启动子智能体，因此没有子智能体运行。该限制的依据是文档与 3.20.17 客户端对 `subagentStart` 输出字段的校验。 |
| 6 · 常驻规则共存 | 尚未运行 | 原文没有记录真实会话结果。 |

通过上述验证只能说明指令在相应时点到达模型。要了解模型遵循规则的频率，还需与常驻规则进行行为对照测试。
