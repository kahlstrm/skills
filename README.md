<!-- Generated automatically from kahlstrm/config. Do not edit manually. -->

# skills

Personal coding-agent skills, automatically mirrored from [`kahlstrm/config`](https://github.com/kahlstrm/config) (`config/agents/skills/`).

> **Note:** Built and tested for [T3 Code](https://github.com/pingdotgg/t3code). Each skill includes fallbacks (`gh`, Markdown, local `codex`) for other harnesses, though your mileage may vary outside T3 Code.

## Install

```sh
npx skills add kahlstrm/skills
```

Or copy/symlink `skills/` into `~/.agents/skills`, `~/.claude/skills`, or `~/.gemini/config/skills`.

## Skills

| Skill | Description |
| --- | --- |
| [`3-way`](skills/3-way/SKILL.md) | Use when the user asks for 3-way or 2-way work, including formalization, verification, benchmarking, investigation, or implementation. Run independent model families in parallel and reconcile their evidence. |
| [`babysit-pr`](skills/babysit-pr/SKILL.md) | Watch a PR through CI and review feedback, fixing issues until green without merging. Use when the user says "babysit", "watch the PR", "watch PR", "fix CI", or "address PR comments". |
| [`commit-pr`](skills/commit-pr/SKILL.md) | Review, commit, and open a pull request, then stop without watching CI. Use whenever committing and opening a PR, or when the user says "commit-pr", "commit and PR", "open a PR", or "submit a PR". |
| [`confidence`](skills/confidence/SKILL.md) | Report how confident we are in a change or claim, rating each by evidence tier with gaps and a verdict. Use when the user asks "how confident are we", "confidence check", "what's verified", or when another skill's report step says to use it. |
| [`full-stop`](skills/full-stop/SKILL.md) | Take the work end to end to a green PR ready for review, without merging. Use when the user says "full stop", even as a closing "Full stop." |
| [`one-pager`](skills/one-pager/SKILL.md) | Render a scannable visual one-pager for a project status update, architecture proposal, or decision briefing, comparing what we do currently against the latest proposal or options. Use when the user asks for a "one-pager", "status report", "project status", "journey so far", "executive summary", or to visualize an architecture, proposal, or initiative's state. |
| [`prove-it`](skills/prove-it/SKILL.md) | Prove a change through direct evidence by closing verification gaps and running a risk-gated counter-review, then report with the confidence skill. Use before opening a PR, or when the user says "prove it", "build confidence", "raise confidence", or "verify and review". |
| [`ship-it`](skills/ship-it/SKILL.md) | Verify with prove-it, ship via PR (watch until green and approved, merge) or direct default-branch push when the repo ships without PRs, and watch post-merge/branch CI/deploy workflows until they finish. Use when the user says "ship it", "ship it with confidence", "full send", "watch and merge", or "merge and watch CI". |

The PR skills compose cleanly: `prove-it` → `commit-pr` → `babysit-pr` → `full-stop` / `ship-it`, each ending with a `confidence` report.

## Mirror & License

This repository is a read-only mirror of `config/agents/skills/` in [`kahlstrm/config`](https://github.com/kahlstrm/config). Changes happen there and sync here automatically on merge to `main`.

Licensed under the [MIT License](LICENSE). Adapted skills preserve their own license files ([`babysit-pr`](skills/babysit-pr/LICENSE), [`full-stop`](skills/full-stop/LICENSE), [`ship-it`](skills/ship-it/LICENSE)), including work adapted from Theo Browne's skills and Mikael Siidorow's `systems`.
