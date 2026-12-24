# cloudload skills

[Agent Skills](https://agentskills.io/) for shipping high-quality software at insane speed.

## Skills

| Skill | What it does |
| --- | --- |
| [cl-plan](cl-plan/SKILL.md) | Turn an idea, issue or change request into testable requirements before implementation. |
| [cl-ship](cl-ship/SKILL.md) | Implement a change, review locally with `cl-review` and drive PR to mergeable. |
| [cl-review](cl-review/SKILL.md) | Review code and report findings. |
| [cl-digest](cl-digest/SKILL.md) | List open PRs across repositories in the order to merge them. Read-only. |
| [cl-crunch](cl-crunch/SKILL.md) | Crunch through decisions one at a time while kicking off work in parallel. |
| [cl-land](cl-land/SKILL.md) | Directly land what you ship with `cl-ship`. ⚠️ Merges the PR and settles the thread where supported. Fire and forget! |

## Installation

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

## Credits

Some ideas in `cl-ship` were inspired by [Theo's tstack](https://github.com/t3dotgg/tstack).

`cl-plan` was inspired by [Matt Pocock's grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md).

## License

[MIT](LICENSE)
