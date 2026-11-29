# mrupd

`/mrupd` is a Claude Code command that ships the current feature branch or open PR in four steps: **M**erge, **R**eadme **U**pdate, **P**ush, **D**eploy. It works in any project because it reads that project's own docs, CI config and scripts instead of assuming them. Every gate blocks: when something is wrong, it stops and says what, rather than shipping around it.

## What it does

| Step | What happens | It stops when |
|---|---|---|
| 0. Target and mode | Picks the PR or branch this session made, and checks it may merge | there is no PR, or more than one could be meant; the PR is a draft, has reviews outstanding, carries a hold label, or sits on an unmerged PR |
| 1. README | Updates the README, and any other living docs the project names, on the branch so it rides in the same PR | |
| 2. Merge | Runs only the checks that cover the changed files (from the CI config), then merges in the repo's own style and cleans up the branch | CI refused to start jobs; a migration, env var or other production setting is missing; the base branch moved under it |
| 3. Deploy | Deploys from the merged default branch by the project's documented path, only what changed, in dependency order | nothing deployable changed; no deploy path is documented; the owner must deploy by hand |
| 4. Verify | Confirms the new code is serving (content, hashed assets, active version or health endpoint), then watches the error logs briefly | verification fails, in which case it rolls back by the project's procedure |

It re-reads git, PR and job state before every irreversible step, because other people and sessions may be merging or deploying at the same time. Long waits run in the background. The report at the end lists what merged, which checks ran and which were skipped (and why), what the README now says, what deployed where, and the evidence that it is live.

## Install

As a plugin, from inside Claude Code:

```
/plugin marketplace add twodxme/mrupd-skill
/plugin install mrupd@mrupd-skill
```

Or copy the command into your own commands folder:

```
curl -fsSL https://raw.githubusercontent.com/twodxme/mrupd-skill/main/commands/mrupd.md -o ~/.claude/commands/mrupd.md
```

Then run it on a branch with an open PR: `/mrupd:mrupd` from the plugin, or `/mrupd` from the copied file.

## Files

| File | What it is |
|---|---|
| `commands/mrupd.md` | The command itself |
| `.claude-plugin/plugin.json` | The plugin manifest |
| `.claude-plugin/marketplace.json` | Lets Claude Code add this repo as a marketplace |

## License

MIT. See `LICENSE`.
