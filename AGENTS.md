# 非防御性写作技能

本仓库包含一个独立的 Agent Skill，名称为 `non-defensive-writing`。写作规范和触发条件见 [SKILL.md](SKILL.md)。

## 安装到 agent

按目标 agent 和安装范围选择父目录。个人安装使用当前用户的目录，项目安装使用目标项目根目录下的相对路径。

| Agent | 个人安装目录 | 项目安装目录（相对于项目根目录） |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |
| [GitHub Copilot](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `~/.copilot/skills/` | `.github/skills/` |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/skills.md) | `~/.gemini/skills/` | `.gemini/skills/` |

在本仓库根目录运行以下命令。将 `parent` 设为所选父目录。项目级安装使用目标项目的绝对路径。

```sh
parent="$HOME/.agents/skills"
dest="$parent/non-defensive-writing"
mkdir -p "$dest"
cp -R SKILL.md agents assets references LICENSE "$dest/"
test -f "$dest/SKILL.md"
```

从远端安装时，先运行 `git clone https://github.com/kopigopi/non-defensive-writing.git` 并进入克隆目录。对于其他支持 Agent Skills 的客户端，将 `parent` 指向该客户端的技能目录。保留 `agents/`、`assets/` 和 `references/` 相对于 `SKILL.md` 的位置，使界面元数据能找到图标、技能正文能找到参考材料。安装后开启新会话，按技能名称调用。
