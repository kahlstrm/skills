# skills

Personal coding-agent skills, automatically mirrored from [`kahlstrm/config`](https://github.com/kahlstrm/config) (`config/agents/skills/`).

> **Note:** Built and tested for [T3 Code](https://github.com/pingdotgg/t3code). Each skill includes fallbacks (`gh`, Markdown, local `codex`) for other harnesses, though your mileage may vary outside T3 Code.

## Install

```sh
npx skills add kahlstrm/skills
```

Or copy/symlink `skills/` into `~/.agents/skills`, `~/.claude/skills`, or `~/.gemini/config/skills`.

## Skills

| Skill | Purpose |
| --- | --- |
| [`one-pager`](skills/one-pager/SKILL.md) | Render a dense, scannable visual one-pager comparing current reality vs. proposal or options. |
| [`confidence`](skills/confidence/SKILL.md) | Rate every supporting claim by session evidence (`Verified live` > `Tested` > `Reasoned` > `Unverified`), list gaps, and give a verdict (`Ship`, `Ship with caveats`, or `Not yet`). |
| [`prove-it`](skills/prove-it/SKILL.md) | Close practical local verification gaps (up to 3 passes), run a single cross-model counter-review, and report with `confidence`. |
| [`commit-pr`](skills/commit-pr/SKILL.md) | Verify with `prove-it`, commit, and open a PR without watching CI. |
| [`babysit-pr`](skills/babysit-pr/SKILL.md) | Watch a PR through CI and review feedback, fixing issues until green without merging. |
| [`full-stop`](skills/full-stop/SKILL.md) | Take work end-to-end to a green, review-ready PR without merging. |
| [`ship-it`](skills/ship-it/SKILL.md) | Verify with `prove-it`, watch until green and approved, merge, and monitor post-merge CI/deploy runs. |

The PR skills compose cleanly: `prove-it` → `commit-pr` → `babysit-pr` → `full-stop` / `ship-it`, each ending with a `confidence` report.

## Mirror & License

This repository is a read-only mirror of `config/agents/skills/` in [`kahlstrm/config`](https://github.com/kahlstrm/config). Changes happen there and sync here automatically on merge to `main`.

Licensed under the [MIT License](LICENSE). `babysit-pr`, `full-stop`, and `ship-it` are adapted from Theo Browne's skills and Mikael Siidorow's `systems` under the MIT license (individual `LICENSE` files preserved in each skill directory).
