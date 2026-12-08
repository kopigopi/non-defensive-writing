# Non-Defensive Writing

非防御性写作技能，尤其为 GPT 等遵循 Darioism 的模型设计。它针对防御型、护栏型、自说自话型、不遵循提示词型和自行扩大工作范围型的写作行为，可能不适合 Gemini 或中国模型。

技能适用于写作、编辑、翻译和对话回复。它要求保留来源的术语与确定程度，直接交付所要求的内容，删除预防性反驳、泛泛的免责声明和未经请求的后续建议。例如，报告一项配置变更时，直接写“请求超时已改为 30 秒。”完整规范和改写示例见 [SKILL.md](SKILL.md)。

## 安装

选择正在使用的 agent 和安装范围。个人安装对自己的项目生效，项目安装随指定项目使用。

| Agent | 个人安装目录 | 项目安装目录（相对于项目根目录） |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |
| [GitHub Copilot](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `~/.copilot/skills/` | `.github/skills/` |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/skills.md) | `~/.gemini/skills/` | `.gemini/skills/` |

在 macOS、Linux 或 Git Bash 中，先把仓库克隆到技能目录之外。以下示例安装给当前用户的 Codex。

```sh
git clone https://github.com/kopigopi/non-defensive-writing.git
cd non-defensive-writing
dest="$HOME/.agents/skills/non-defensive-writing"
mkdir -p "$dest"
cp -R SKILL.md agents assets references LICENSE "$dest/"
```

使用其他 agent 时，把 `dest` 改为表中对应目录下的 `non-defensive-writing`。项目安装请填写目标项目的绝对路径，例如 `dest="/path/to/project/.claude/skills/non-defensive-writing"`。其他支持 Agent Skills 的客户端可按其文档指定技能目录，保持 `non-defensive-writing/SKILL.md` 这一层级。

打开新的 agent 会话，即可在写作任务中点名使用 `non-defensive-writing`。

## 许可证

[MIT License](LICENSE) © 2026 kopigopi。
