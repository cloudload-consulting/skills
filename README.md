# cloudload skills

[Agent Skills](https://agentskills.io/) for coordinating work, reviewing changes and shipping software.

| Skill | What it does |
| --- | --- |
| [cl-crunch](cl-crunch/SKILL.md) | Work through one decision at a time while approved work runs in parallel. |
| [cl-review](cl-review/SKILL.md) | Check a diff against the request and report findings without editing files. |
| [cl-ship](cl-ship/SKILL.md) | Implement, verify, run `cl-review` and follow CI and feedback through human handoff. Never merge. |
| [cl-land](cl-land/SKILL.md) | When explicitly invoked, run `cl-ship`, merge the PR and settle the thread where supported. |

## Install and update manually

Use a **global** install for personal projects. Choose a **project** install when teammates or customers should get a reviewed copy on checkout. Keep `cl-review` alongside `cl-ship`. `cl-land` requires both.

### Global

```sh
# Install all skills from GitHub
npx skills add cloudload-consulting/skills -g --all

# Update only skills from this source
npx skills update -g --source cloudload-consulting/skills
```

### Project

Run from the target repository root.

```sh
# Install all skills from GitHub
npx skills add cloudload-consulting/skills -p --all

# Update only skills from this source
npx skills update -p --source cloudload-consulting/skills
```

### When both copies exist

[Claude Code](https://code.claude.com/docs/en/skills) prefers personal skills over project skills with the same name. [Codex](https://learn.chatgpt.com/docs/build-skills) can show both. Avoid duplicate installs when a specific version matters. A direct command can still select a personal copy even with this guidance in the project's `AGENTS.md`:

```markdown
When using cloudload skills, read the repository-local
SKILL.md files under .agents/skills/ directly.
```

## Credits

Some ideas in `cl-ship` were inspired by [Theo's tstack](https://github.com/t3dotgg/tstack).

## License

[MIT](LICENSE)
