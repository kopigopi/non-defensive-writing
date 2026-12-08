# Non-Defensive Writing

English · [简体中文](README.zh-CN.md)

This skill aims to keep defensive compliance by large language models (LLMs) from interfering with the user's task or interests. It is designed especially for models such as GPT that follow Darioism. It addresses defensive writing, excessive emphasis on guardrails, answering questions of the model's own choosing, disregarding prompts, and expanding the scope of work without being asked.

Use it for writing, editing, translation, and chat replies. The skill calls for preserving the source's terminology and degree of certainty, delivering the requested work directly, and removing preemptive rebuttals, generic disclaimers, and unsolicited suggestions. For example, a configuration update can simply say, “The request timeout is now 30 seconds.” See the [writing rules and revision examples](SKILL.md).

## Installation

Choose your agent and installation scope. A personal installation applies across your projects. A project installation applies within the selected project.

| Agent | Personal directory | Project directory (relative to the project root) |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |
| [GitHub Copilot](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `~/.copilot/skills/` | `.github/skills/` |
| [Antigravity CLI](https://antigravity.google/docs/skills/) | `~/.gemini/config/skills/` | `.agents/skills/` |

On macOS, Linux, or Git Bash, clone the repository outside the skills directory. This example installs the skill for the current user in Codex.

```sh
git clone https://github.com/kopigopi/non-defensive-writing.git
cd non-defensive-writing
dest="$HOME/.agents/skills/non-defensive-writing"
mkdir -p "$dest"
cp -R SKILL.md agents assets references LICENSE "$dest/"
```

For another agent, set `dest` to its directory from the table followed by `/non-defensive-writing`. For a project installation, use the project's absolute path, for example `dest="/path/to/project/.claude/skills/non-defensive-writing"`. For other Agent Skills clients, use the client's documented skills directory and preserve the `non-defensive-writing/SKILL.md` layout.

Start a new agent session and request `non-defensive-writing` by name in a writing task.

## License

[MIT License](LICENSE) © 2026 kopigopi.
