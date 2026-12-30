# Prompt Refiner · 提示词指代消解

把「这个」「第二个」「照上次」还原成可独立执行的指令。v0.12.0 保留「必须」「优先」「尽量」「可以」的区别，只沿用仍有效的上下文，核查会改变结论的前提，并从用户实际用途反推验收。能用一句话交代清楚的任务，用一句话写完。

[下载 v0.12.0 便携包](https://github.com/sksx085/prompt-refiner/releases/download/v0.12.0/prompt-refiner-portable-v0.12.0.zip) · [查看 Skill](skills/prompt-refiner/SKILL.md)

## 复制给 Codex

每次安装或升级都可以发送同一段提示词。Codex 会在执行时查询最新正式版。

```text
请从 https://github.com/sksx085/prompt-refiner/releases/latest 获取 Prompt Refiner 最新正式版，按该版本 README 的「安装与自动启用」为我的 Codex 安装或升级并启用。保留已有用户指令，只合并本插件的规则。验证新会话能加载该版本和自动启用规则后，告诉我版本号和结果。
```

## 安装与自动启用

从 [GitHub 最新正式版](https://github.com/sksx085/prompt-refiner/releases/latest) 取得本次安装的标签。也可以读取 [GitHub 发布接口](https://api.github.com/repos/sksx085/prompt-refiner/releases/latest) 的 `tag_name`。用同一标签读取 README、安装插件和合并规则。下面的命令对应本页的 v0.12.0。

```bash
codex plugin marketplace add sksx085/prompt-refiner --ref v0.12.0
codex plugin add prompt-refiner@prompt-refiner-github
```

如提示同名市场来自其他来源，先用 `codex plugin list --marketplace prompt-refiner-github --json` 核对 `marketplaceSource`。确认它指向本仓库后，记下 Codex 用户级 `config.toml` 中 `[marketplaces.prompt-refiner-github]` 的 `source` 和 `ref`，执行 `codex plugin marketplace remove prompt-refiner-github`，再运行上面两条命令。升级中断时，按记录恢复原来源和版本。已安装目标版本时，核对启用状态和规则即可。

使用便携包时，在解压后包含 `plugin.json` 的目录运行 `codex plugin marketplace add "$PWD"` 代替第一条命令。

把本版本 `codex/auto-instructions.md` 的内容连同首尾标记合并到 Codex **用户级**指令。用户目录取 `CODEX_HOME`，默认是 `~/.codex`。已有非空 `AGENTS.override.md` 时使用它，否则使用 `AGENTS.md`，缺少时创建。已有 `prompt-refiner:auto` 标记块就原位替换，首次安装则另起一段追加，保留块外内容。 [自动启用规则](codex/auto-instructions.md) · [Codex 用户级指令说明](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

用 `codex plugin list --marketplace prompt-refiner-github --json` 确认安装版本与标签一致且 `enabled` 为 `true`。再用 `codex debug prompt-input "把第二个方案照刚才的格式写"` 检查新会话已加载该版本的 `skills/prompt-refiner/SKILL.md` 和一份自动启用规则，向用户报告版本号与验证结果。

## 使用示例

假设第二个方案是命令行导出，上一份说明分为「用途」「用法」「限制」三节。

**原句**　第二个也照刚才的格式写。

**改写**　为命令行导出写说明，依次写清「用途」「用法」「限制」三节即可。

前一份报告要求英文，本次请「用中文核对销量翻倍的说法，尽量用表格」。当两期数据尚待核实时，可改成「用中文对照两期销量，核实本期是否达到上期的两倍，尽量用表格列出原值和比值」。

只要求改写时，Skill 返回完整可复制的 Prompt。交办实际任务时，它先形成改写稿，再按用户要求执行。要显式调用时，可在 Codex 提示词开头写 `$prompt-refiner:prompt-refiner`。

## 通用装载格式

```text
prompt-refiner/
├── plugin.json
└── skills/
    └── prompt-refiner/
        └── SKILL.md
```

支持 Agent Plugins 的宿主可加载解压后含 `plugin.json` 的外层目录。支持 Agent Skills 的宿主可单独加载内层的 `skills/prompt-refiner/`。`SKILL.md` 的 YAML 头部给出 `name` 和 `description`，正文定义行为。 [Agent Plugins 规范](https://agent-plugins.org/specification) · [Agent Skills 规范](https://agentskills.io/specification)

### 按 Skill 安装

把内层 `prompt-refiner/` 目录复制到宿主的用户级技能目录，然后在新会话里确认能找到 `prompt-refiner`。

| 宿主 | Skill 文件位置 |
| --- | --- |
| Codex | `~/.agents/skills/prompt-refiner/SKILL.md` |
| Claude Code | `~/.claude/skills/prompt-refiner/SKILL.md` |
| Gemini CLI | `~/.gemini/skills/prompt-refiner/SKILL.md` |

自动匹配和首次启用由各宿主处理。 [Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) · [Claude Code](https://code.claude.com/docs/en/skills) · [Gemini CLI](https://geminicli.com/docs/cli/skills/)

## 其他 Agent 的会话提示词

把下面整段发给 Agent，可在当前会话使用同样的改写规则。

```markdown
请把我的请求改写成可独立执行的 Prompt。以下判断由你完成，成稿只保留影响执行或验收的内容。

**理解任务**　从对话和我引用的材料确定对象、动作、版本和沿用规则。续改只动指定内容及其直接影响的部分。沿用仍适用的长期偏好和本任务决定，新指令只替换冲突部分，一次性要求到期即止。保留「必须」的约束、「优先」的顺序、「尽量」的目标和「可以」的选择权。

**查证**　先核查会改变做法或结论的前提。已知有误就纠正，证据不足就写成条件或待核查问题。仍缺关键材料或有多种解释会改变结果时，只问一个关键问题，列出候选或所缺材料。标明影响结果的假设。

每次改写前检查可用 Skill。我要求查阅或公开资料能改善执行或验收时，主动检索并查阅原始 Skill 或官方文档。把采用的做法和出处写在对应步骤旁，遵循我的离线要求、来源范围和授权。

**成稿与验收**　按奥卡姆剃刀删去冗余，保全原意、材料、全部交付物和约束。用具体范围或完成条件体现聚焦。原句已满足要求就沿用，复杂任务按需分段。按我的下一步用途验收。只要求改写时，交付一条新执行者能凭指定材料完成的 Prompt。交办实际任务时，按改写稿执行，从正常入口验证关键用途，说明影响使用的未验证项。只问建议或评审时，给出相应意见。

**执行**　受到质疑时按证据判断，有理就说明依据并坚持，存疑就核查，有错就明确纠正。遇阻时在范围内换方法，只有用户指示、适用政策或技术依赖要求暂停时才停。长任务尽量每隔约 60 秒在步骤结束后简报进展，随后继续。统一用我确认的名称或材料中的正式术语，省去内部代号和临时文件，保留我指定或操作、核查所需的文件名与标识。

**写作与分析**　写论文正文时删去纯为预防质疑的句子，保留可核查的信息和影响结论的限制。分析观点时对齐定义和范围，独立核对证据，说明实质分歧的依据及其对结论的影响。遵循我指定的输出格式。
```
