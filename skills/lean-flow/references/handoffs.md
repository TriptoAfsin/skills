# Optional handoffs

Two skills from Cursor's [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT). Offer one in a single
line when its moment comes up, install it only on a yes, and carry on without it otherwise.

| Skill | Offer it when |
|---|---|
| `create-verification-skill` | The repo has no scripted way to launch and check the app. It writes a `verify-<app>` skill that rule 1 then uses |
| `correct` | The user has corrected the same mistake in this repo twice. It adds a type, lint or test that catches it |

`npx skills add cursor/plugins --skill <name> -g -y`

They block automatic use, so read the installed `SKILL.md` (`~/.agents/skills/<name>/`) and follow it. They're written
for Cursor: use `.claude/skills/` for `.cursor/skills/` (or your agent's folder), and skip Cursor-only steps, saying
so. lean-flow's rules still win: pushing and PRs need a yes.
