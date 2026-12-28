---
name: ponytail-help
description: >
  快速查阅 Ponytail 的级别、技能和命令。只展示一次。
  当用户输入 /ponytail-help，或询问「Ponytail 帮助」「怎么使用 Ponytail」时使用。
---

# Ponytail 使用帮助

调用时展示这张速查表。只展示一次，不要改变模式、写入标记文件或持久化任何内容。

## 级别

| 级别 | 触发命令 | 行为 |
|---|---|---|
| **Lite** | `/ponytail lite` | 按要求实现，用一句话指出更简单的方案。 |
| **Full** | `/ponytail` | 默认级别。做最小且完整的改动，在逻辑需要时补充检查，并在回复中说明跳过的工作和风险。 |
| **Ultra** | `/ponytail ultra` | 还会审视需求，在动手前对不合理的部分提出异议。 |

所选级别会一直生效，直到再次切换或会话结束。

## 技能

| 技能 | 触发命令 | 用途 |
|---|---|---|
| **ponytail** | `/ponytail` | 启用懒人模式。尽量少写新代码，在回复中清楚说明省略的工作和风险。 |
| **ponytail-review** | `/ponytail-review` | 审查代码变更（diff），检查缺陷、安全性、负载、缺失的测试、速度及可精简之处。每个问题都说明后果和修复办法。 |
| **ponytail-audit** | `/ponytail-audit` | 按相同标准审计整个仓库，并按重要程度排列问题。 |
| **ponytail-debt** | `/ponytail-debt` | 汇总 `shortcut:` 注释，生成可跟踪的技术债清单。 |
| **ponytail-gain** | `/ponytail-gain` | 展示实测收益，包括代码量减少、成本降低和速度提升。 |
| **ponytail-task-to-pr** | `/ponytail-task-to-pr` | 从任务出发，编写代码、创建 GitHub PR，逐轮审查并处理问题，交付经过审查的 PR。仅在你明确调用时运行。 |
| **ponytail-help** | `/ponytail-help` | 显示本速查表。 |

在 Codex CLI 和 IDE 扩展中，用 `$ponytail:ponytail`、`$ponytail:ponytail-review` 或 `$ponytail:ponytail-help` 等形式调用技能。Claude Code 和 OpenCode 使用上表中的斜杠命令。OpenCode 为所有技能都提供了对应的斜杠命令。

## 关闭模式

发送「stop ponytail」或「normal mode」，也可以使用 `/ponytail off`。随时可用 `/ponytail` 恢复。

## 信息栏（Claude Code）

`/ponytail band` 会隐藏提示框上方的信息栏，再执行一次即可恢复显示。也可以用 `/ponytail band on` 和 `/ponytail band off` 直接控制显示与隐藏。当前级别保持不变。

`/ponytail band import` 会把过去的 Claude Code 会话及其成本、智能体耗时和 token 用量导入看板。

## 配置默认模式

默认模式为 `full`，每次会话开始时自动启用。可以通过以下两种方式修改。

**环境变量**优先级最高。

```bash
export PONYTAIL_DEFAULT_MODE=ultra
```

**配置文件**位于 `~/.config/ponytail/config.json`，Windows 下为 `%APPDATA%\ponytail\config.json`。

```json
{ "defaultMode": "lite" }
```

将默认值设为 `"off"` 即可关闭会话启动时的自动激活，需要时用 `/ponytail` 手动启用。

优先级从高到低依次为环境变量、配置文件、内置默认值 `full`。

## 更新

要启用自动更新，打开 `/plugin`，进入 Marketplaces，选择 ponytail，再选择 Enable auto-update。设置一次后，Claude Code 就会在启动时拉取新版本。收到提示后运行 `/reload-plugins`。若要手动更新，依次运行 `/plugin marketplace update ponytail` 和 `/reload-plugins`。

如果无法识别 `/plugin`，说明 Claude Code 版本过旧。运行 `npm install -g @anthropic-ai/claude-code@latest` 或 `brew upgrade claude-code` 更新，然后重启。其他宿主使用各自的更新流程。

## 更多资料

查看[完整文档和示例](https://github.com/DietrichGebert/ponytail)。
