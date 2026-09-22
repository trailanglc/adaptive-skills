# adaptive-skills

Three Cursor / Claude Code agent skills that scale design, interface, and security work to the size of the task.

| Skill | Responsibility |
| --- | --- |
| [`adaptive-system-design`](adaptive-system-design/) | Architecture, data, APIs, deployment boundaries |
| [`adaptive-ui-design`](adaptive-ui-design/) | Interfaces, prototypes, visual craft |
| [`adaptive-web-security`](adaptive-web-security/) | Auth, sessions, XSS/CSRF, secrets, trust boundaries |

Install one folder or all three. They call each other by name; they are not one combined skill.

For new projects the skills prefer **Go** backends and **React / Next.js** clients. Existing stacks stay put unless you ask to change them. Vietnamese install notes live in each skill's `README.vi.md`.

## Install

Copy a skill directory into the project or your user skills folder:

```bash
# Cursor — project
cp -R adaptive-system-design .cursor/skills/
cp -R adaptive-ui-design .cursor/skills/
cp -R adaptive-web-security .cursor/skills/

# Cursor — all projects
cp -R adaptive-system-design ~/.cursor/skills/
cp -R adaptive-ui-design ~/.cursor/skills/
cp -R adaptive-web-security ~/.cursor/skills/
```

Claude Code uses `.claude/skills/` or `~/.claude/skills/` the same way. Keep each folder intact, including `references/`, and for UI also `craft/`, `templates/`, and `upstream/`.

Then name the skill in the request, for example:

> Use adaptive-ui-design to prototype a SaaS landing as `index.html`.
> Use adaptive-web-security to review the login session and CSRF path.
> Use adaptive-system-design for the orders API and data ownership.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
