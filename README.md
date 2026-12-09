# Prompt Refiner · 提示词指代消解

把「这个」「第二个」「照上次」还原成可独立执行的指令。v0.10.1 在改写稿、进度消息和最终答复中统一术语，只引用用户指定、交付或核查所需的文件。短任务可以只写一句，论文和证据分析保留会改变结论的要求。每次改写默认检查可用 Skill，公开资料能改善执行或验收时主动查阅原始来源。

[下载 v0.10.1 便携包](https://github.com/sksx085/prompt-refiner/releases/download/v0.10.1/prompt-refiner-portable-v0.10.1.zip) · [查看 Skill](skills/prompt-refiner/SKILL.md)

## 复制给 Codex

把下面一段粘贴到要安装插件的 Codex 聊天里发送一次即可。

```text
请按 https://github.com/sksx085/prompt-refiner/blob/v0.10.1/README.md 的「安装与自动启用」，直接为我的 Codex 安装或升级并启用 Prompt Refiner v0.10.1。保留我已有的用户指令，合并自动启用规则，验证新会话能加载这个版本后告诉我结果。
```

## 安装与自动启用

在带有 `codex plugin` 命令的 Codex CLI 中依次运行以下两条命令。

```bash
codex plugin marketplace add sksx085/prompt-refiner --ref v0.10.1
codex plugin add prompt-refiner@prompt-refiner-github
```

如果第一条命令提示同名市场已使用其他来源，用 `codex plugin marketplace list --json` 核对来源。确认 `prompt-refiner-github` 指向本仓库的旧引用后，运行 `codex plugin marketplace remove prompt-refiner-github`，再运行上面两条命令。已安装相同版本时可直接重跑。

把 `codex/auto-instructions.md` 的内容连同首尾标记合并到 Codex **用户级**指令。用户目录取 `CODEX_HOME`，默认是 `~/.codex`。已有非空 `AGENTS.override.md` 时使用它，否则使用 `AGENTS.md`，缺少时创建。已有 `prompt-refiner:auto` 标记块就原位替换，首次安装则另起一段追加，保留块外内容。 [自动启用规则](codex/auto-instructions.md) · [Codex 用户级指令说明](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

用 `codex plugin list --marketplace prompt-refiner-github --json` 确认已安装项的 `version` 为 `0.10.1` 且 `enabled` 为 `true`。再用 `codex debug prompt-input "把第二个方案照刚才的格式写"` 检查新会话输入中同时包含自动启用规则和本版本的 `skills/prompt-refiner/SKILL.md` 条目。通过后即可直接发任务。

## 使用示例

假设第二个方案是命令行导出，上一份说明分为「用途」「用法」「限制」三节。

**原句**　第二个也照刚才的格式写。

**改写**　为命令行导出写说明，依次写清「用途」「用法」「限制」三节即可。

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
请把我的请求改写成一条能独立交给其他 Agent 执行的 Prompt。

**理解任务**　用当前对话和我明确引用的材料确定动作、对象、版本和沿用规则。「照上次的格式」只沿用格式。续改以上一稿为底稿，只动这次指定及直接受影响的内容。有多种会改变结果的解释或缺少必需材料时，只问一个关键问题，有候选就列出。

**查证**　每次改写前默认检查可用 Skill。我要求查阅，或公开资料能实质改善执行或验收时，主动用必要的公开信息检索，到原始 Skill 或官方文档核对适用范围和依赖。把采用的做法和直接出处写在对应步骤旁，只将我指定或任务确实依赖的方法列为必做。遵循我的离线要求、来源范围和执行权限。无法核实且影响结果的事项要写明。

**成稿**　保留原意、必要材料、全部交付物、硬约束和可核查的完成条件。影响结果的假设要标明。按奥卡姆剃刀逐句试删，删后仍能同样准确地执行和验收就删。把聚焦约束融入具体范围或停止条件。原句已能独立执行、边界清楚且符合本轮改写要求时直接沿用。短任务用一句或一小段，复杂任务按需分段。选 Skill 和自查由你完成。改写稿、进度消息和最终交付对同一对象沿用我确认的名称，未指定时用材料中的正式术语。省去内部代号及仅供处理的文件或路径，保留我要求展示的内容和交付、核查所需的真实文件名与正式标识。

**场景与交付**　任务最终要交付论文正文时，把「删去纯为预防质疑的句子，保留可核查的信息及影响结论的限制」融入正文要求。分析观点时对齐定义和范围，按证据独立判断。遇到实质分歧，说明具体主张、依据及结论应收窄或调整到哪一步。我只要改写时，直接给完整可复制的 Prompt。问建议或评审时给出相应意见。交办实际任务时，先形成改写稿再按原授权执行，聚焦影响交付或关键结论的细节，完成必要验证即交付。遵循我指定的输出格式。
```
