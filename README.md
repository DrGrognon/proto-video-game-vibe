# proto-video-game-vibe

Zero-shot game prototype bake-off: one prompt, several models, each alone in its own Orca
worktree, no human in the loop; then compare the results side by side.

## Use

Open a Claude Code session at the root of this repo (in Orca) and type:

```
/proto A top-down twin-stick shooter where the arena shrinks every 30 seconds…
```

The orchestrator (`.claude/skills/proto/SKILL.md`):

1. saves the prompt verbatim and prefixes it with the shared rules in `harness/brief-header.md`
   (everything in `game/`, static `game/index.html`, no build step, no questions, write
   `game/DONE.md` when finished);
2. runs `bin/proto-run`, which creates one worktree per line of `harness/targets.tsv`
   (`<slug>--<label>`) and launches that agent/model/effort with the brief;
3. waits with `bin/proto-wait` until every `game/DONE.md` exists (2 h timeout);
4. serves `bin/proto-compare` at http://localhost:8765/: every game in an iframe, side by side,
   with time, tokens and estimated cost per model.

Manual equivalent: `bin/proto-run <slug> prompt.md`, `bin/proto-wait <slug>`,
`bin/proto-compare <slug>`.

More contenders on a run that already exists (kept or not), with the same brief:
`bin/proto-run --add <slug> <targets-file>`, then wait and compare as above.

Then ask the orchestrator to **keep** the run (`bin/proto-keep <slug> [note]`: snapshot of the
games + frozen stats in `runs/<slug>/`, worktrees removed) or **discard** it
(`bin/proto-discard <slug>`). Kept runs: `ls runs/*/KEPT`.

## Kept runs

Kept runs are versioned in a separate repository, checked out as `runs/` (ignored by this one).
To get them, from the root of this repo:

```
git clone git@github.com:DrGrognon/proto-video-game-vibe-runs.git runs
```

Then `bin/proto-compare <slug>` shows any of them. `bin/proto-keep` commits each kept run in
`runs/`; pushing it is up to you (`git -C runs push`). Without the clone, the first keep creates
an empty `runs/` repository instead.

## Time, tokens, cost

`bin/proto-stats <slug>` reads the agents' own transcripts (`~/.claude/projects/…`,
`~/.codex/sessions/…`), subagents included:

- time = first transcript event → `game/DONE.md` written;
- tokens in = input + cache reads + cache writes, tokens out = output (reasoning included);
- cost = tokens × API list price in `harness/pricing.tsv`. This is an API-equivalent estimate,
  not what a subscription bills. Models missing from the file are shown as "not priced"
  (e.g. Codex's `codex-auto-review` guard).

Usage logged more than 5 min after `DONE.md` is ignored, so chatting with an agent afterwards
doesn't skew the numbers.

## Targets

`harness/targets.tsv` (TAB-separated). Default: Claude Code `claude-fable-5-2` high, Codex
`gpt-6.2-astra` high. Add a line to add a contender; pass another file as 3rd arg of
`bin/proto-run` for a one-off run.

## Files

- `runs/<slug>/` (gitignored): prompt, full brief, launch receipts, `launches.tsv`, comparison site.
  Paths in them are stored with `~` for the home directory.
- `runs/` is a separate git repository (see Kept runs): `bin/proto-keep` commits each kept run
  there, with the harness commit in `KEPT` and in the commit message. It is kept out of this repo
  on purpose: worktrees share a repo's whole history, so runs tracked here, even on another
  branch, would be readable by the implementers.
- Implementer worktrees are plain Orca worktrees: delete them from Orca when done.
- No `CLAUDE.md`/`AGENTS.md` on purpose: they would be checked out in every worktree and leak
  into the implementers' context. The orchestrator skill is `disable-model-invocation`, so the
  Claude implementer never sees it.
