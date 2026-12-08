# Non-Defensive Writing

The skill name is `non-defensive-writing`. See [SKILL.md](SKILL.md) for its writing rules and when to apply them.

## Install the skill

Choose the parent directory for the target agent and scope. Personal paths are under the current user's home directory. Project paths are relative to the target project's root.

| Agent | Personal directory | Project directory (relative to the project root) |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |
| [GitHub Copilot](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `~/.copilot/skills/` | `.github/skills/` |
| [Antigravity CLI](https://antigravity.google/docs/skills/) | `~/.gemini/config/skills/` | `.agents/skills/` |

When installing from GitHub, run `git clone https://github.com/kopigopi/non-defensive-writing.git` and enter the cloned repository. From the repository root, run the commands below with `parent` set to the selected directory. For project installations, use an absolute path into the target project.

```sh
parent="$HOME/.agents/skills"
dest="$parent/non-defensive-writing"
mkdir -p "$dest"
cp -R SKILL.md agents assets references LICENSE "$dest/"
test -f "$dest/SKILL.md"
```

For other Agent Skills clients, set `parent` to the client's skills directory. Preserve the locations of `agents/`, `assets/`, and `references/` relative to `SKILL.md` so the interface metadata can locate the icon and the skill can link to its references. Start a new session and invoke the skill by name.
