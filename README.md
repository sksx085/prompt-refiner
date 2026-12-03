# Prompt Refiner · 提示词指代消解

把短指令里的「这个」「第二个」「照上次」还原成具体对象、动作、版本或规则。Skill 使用当前对话和用户明确引用的材料。多个对象都说得通时，只问一个能确定指向的问题。

v0.7.0 把任务改写、通用设定和场景设定合成一条可独立使用的 Prompt。每次改写都写清核心目标、交付物和完成条件，优先处理会影响交付或结论的细节。论文写作和证据分析分别加入适用的设定。

[下载 v0.7.0 源码 ZIP](https://github.com/sksx085/prompt-refiner/archive/refs/heads/release/v0.7.0.zip) · [查看 SKILL.md](skills/prompt-refiner/SKILL.md)

## 示例

假设第二个方案是「命令行导出」，上一份说明用了「用途」「用法」「限制」三节。

**原句**　第二个也照刚才的格式写。

**改写**　为命令行导出写一份说明，依次包含「用途」「用法」「限制」三个小节。优先补足会影响读者使用的细节，三个小节齐全后交付。

当你只要求改写时，Skill 返回一条可复制的完整指令。交办任务时，Agent 先形成改写稿，再按改写后的 Prompt 继续。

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

### 在 Codex 里一键安装

在已安装 Codex CLI 的终端运行下面这条命令。安装后，Skill 会在新的 Codex 会话里可用。

```bash
codex plugin marketplace add sksx085/prompt-refiner --ref release/v0.7.0 && codex plugin add prompt-refiner@prompt-refiner-github
```

### 从旧版升级

如果此前用本仓库的 v0.3.0 或 v0.5.0 命令安装过，运行下面一条，更新本仓库的专用市场并安装新版。

```bash
codex plugin marketplace remove prompt-refiner-github && codex plugin marketplace add sksx085/prompt-refiner --ref release/v0.7.0 && codex plugin add prompt-refiner@prompt-refiner-github
```

从终端开启一个使用新版 Skill 的 Codex 会话。

```bash
codex '$prompt-refiner:prompt-refiner 请先改写我的原始 Prompt，合入聚焦核心目标的约束和适用的设定。请确认就绪，等我发送内容。'
```

## 可直接转发的提示词

```text
请启用 prompt-refiner（提示词指代消解）。技能文件在这里
https://raw.githubusercontent.com/sksx085/prompt-refiner/refs/heads/release/v0.7.0/skills/prompt-refiner/SKILL.md

如果当前 Agent 支持 Agent Skills，请通过它的官方入口把该文件装为用户级 prompt-refiner Skill，保留已有配置，并确认能发现它。宿主支持自动匹配时，让它在下面的情形使用这个 Skill。若无法安装，请在当前会话直接使用下面的规则。

1. 当我的短指令里有「这个」「第二个」「照上次」等会影响结果的指代或省略，从当前对话和我明确引用的材料确定对象、动作、版本和沿用规则，保留原意和约束。
2. 能确定时，写清核心目标、交付物和完成条件，并把适用设定合入同一条 Prompt。出现多个合理候选或缺少必要上下文时，只问一个能消歧的问题，有候选就列出来。
3. 每条改写稿都带上聚焦约束。优先处理影响交付、正确性、关键结论或验收的细节。次要问题简记后回到主任务。完成所需交付和必要验证后直接给出结果。
4. 生成或改写论文正文时，删掉纯为预防质疑的句子。提取有实质内容的信息并写成可核查的陈述，写清会影响结论的实际限制。
5. 分析观点时，独立核对主张与证据。对齐定义、范围和比较口径。有实质分歧时，指出具体主张、关键依据和对结论的影响。
6. 我只要求改写时，给出完整的新 Prompt。交办任务时，先形成完整改写稿，再按它执行。
```
