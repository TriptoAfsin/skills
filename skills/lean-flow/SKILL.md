---
name: lean-flow
description: House rules for the dev loop around the code - GitHub CLI (PRs, review comments, releases, CI, advisories), verification and E2E in the user's browser tool, debugging from a reproduced bug to a proven fix, Railway, Cloudflare wrangler, Supabase and any other platform CLI (pin the target, dry-run first, secrets by name only), reusing existing components and the design system before creating new ones, cleaning up servers, browsers and containers, and a Done / Left / Blocked summary. Use when running gh or any platform CLI (Vercel, Stripe, EAS), opening a PR or release, checking CI, answering PR comments, fixing a bug or failing test, refactoring, claiming a speedup, verifying a change in the browser, writing or running E2E tests, deploying, setting env vars or secrets, reading logs, running migrations, choosing which tool to use, writing or changing code in an existing codebase, finishing a task that started servers or containers, wrapping up any dev task, or when the user asks to update this skill.
metadata:
  version: "1.2.0"
---

# lean-flow

These are the house rules. The command details live in the vendor skills (`playwright-cli`, Railway's `deploy` /
`deployment` / `environment` / `service` / `status`, `railway-docs`). Read only the reference you need:

| Doing | Read |
|---|---|
| Anything with `gh`: PRs, releases, CI, issues, API, advisories | [references/github.md](references/github.md) |
| Checking a change works: typecheck, unit, build, browser, E2E, what else it could break, speed claims | [references/verify-e2e.md](references/verify-e2e.md) |
| Fixing a bug or a failing test | [references/debug.md](references/debug.md) |
| Railway: deploy, logs, variables, services | [references/railway.md](references/railway.md) |
| Cloudflare: Workers, Pages, D1, R2, KV, secrets, deploys | [references/cloudflare.md](references/cloudflare.md) |
| Supabase: local stack, migrations, `--remote`, secrets, edge functions | [references/supabase.md](references/supabase.md) |
| Choosing between tools (e.g. playwright-cli vs agent-browser), or any other CLI (Vercel, Stripe, EAS, cloud, Docker ...) | [references/cli.md](references/cli.md) |
| Writing code: reusing existing components, functions, classes and the design system; refactoring safely | [references/reuse.md](references/reuse.md) |
| Finishing a task that started servers, browsers or containers, or removing worktrees | [references/cleanup.md](references/cleanup.md) |
| Ending a task (or stopping partway): the ✅ Done / ⏳ Left / 🚧 Blocked summary, and how to change its format | [references/report.md](references/report.md) |
| Optional: generating a verify skill for a repo, stopping a repeated mistake | [references/handoffs.md](references/handoffs.md) |

## Always

0. **CLI first, and the user's own tools.** Prefer a CLI over a dashboard. When several tools could do the job,
   detect the one to use (user, then repo, then what's installed) and ask once only if it's still open
   ([cli.md](references/cli.md) §0).
1. **The repo's own rules win.** If the repo has a verify skill, `VERIFY.md`, `npm run verify` or deploy notes in its
   AGENTS.md, use those. These references are the defaults for repos that don't.
2. **Check which account and target a CLI points at before acting** (`git remote -v`, `gh auth status`,
   `railway status`, the tool's whoami), and pass the target explicitly on every write.
3. **Pushing, deploying, merging, releasing and changing variables need my yes**, unless I asked for that exact action.
   On Railway, pushing to `main` often *is* deploying.
4. **Never print secrets.** Report variable names or pass/fail, never values. Never read `.env` into chat.
5. **Never submit forms or fire webhooks against live credentials** while testing.
6. **A task isn't done until it has been checked**, and the evidence (command plus result, or a screenshot) goes in the answer.
7. **Leave the machine the way you found it.** Snapshot before (`scripts/dev-leftovers.sh` on macOS/Linux, `.ps1` on Windows), clean up after, and only stop what you started.
8. **End with a status summary.** ✅ Done (checked), ⏳ Left, 🚧 Blocked (on whom, and what's needed), one line per
   item, empty sections left out. The user can override the format in `.agents/lean-flow.md` (repo) or
   `~/.agents/lean-flow.md` (global); see [report.md](references/report.md).
9. **Reuse before you create.** Before writing a new component, function, hook or class, search the codebase for
   one that already does the job and use it (as is, with its props, or extended), e.g. the existing dropdown instead
   of a new one. Create new only when nothing fits, and say why ([reuse.md](references/reuse.md)).
10. **Respect the design system.** If the repo has one (components, tokens, theme, `DESIGN.md`), build with it: no
    hard-coded colours or sizes where a token exists, no second UI library for what it already covers.

## Updating this skill

This file has a `metadata.version`. When the user asks to update the skill, or a step here refers to something that
doesn't exist any more, run `npx skills update lean-flow -g -y` (installed per project: `-p` instead of `-g`), then
read the new `SKILL.md` and go on with it. Changes load fully in the next session.
