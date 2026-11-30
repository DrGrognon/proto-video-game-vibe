---
name: proto
description: "Orchestrate a zero-shot game prototype run: launch the same brief on each target model in its own Orca worktree, wait, then open the side-by-side comparison."
disable-model-invocation: true
argument-hint: "<prototype prompt, or path to a prompt file>"
---

# /proto — zero-shot prototype bake-off

You are the orchestrator. You never write game code yourself and never touch implementer
worktrees: the point is to compare what each model does alone. Run commands from the main
checkout (`git rev-parse --show-toplevel` of this repo).

Input: $ARGUMENTS

1. **Prompt.** If the input is a file path, use it. Otherwise write the user's text verbatim
   (no rewording, no additions — every model must get the same thing) to
   `runs/_incoming/<slug>.md`. Pick a short kebab-case slug from the idea (`neon-snake`),
   adding `-2`, `-3`… if `runs/<slug>/` already exists.
2. **Targets.** Default is `harness/targets.tsv`. If the user named other models/efforts for this
   run, write a temporary targets file with the same TAB-separated format and pass it as 3rd arg.
3. **Launch.** `bin/proto-run <slug> <prompt-file> [targets-file]`. Then read
   `runs/<slug>/launches.tsv` and check each `runs/<slug>/launch-<label>.json`:
   `result.launch.prompt.outcome` must be `journaled` or `handed-to-terminal`. Report one line per
   target (label, worktree, handle). If a launch failed, report its exact error; do not relaunch
   on your own without the `--retry-launch <operationId>` the error gives.
4. **Wait.** Run `bin/proto-wait <slug>` in the background (`run_in_background`) and end your
   turn; you are notified when it exits. Do not poll, and never send input to an implementer —
   if one appears stuck (e.g. on a permission menu, visible with
   `orca-ide terminal read --terminal <handle> --json`), tell the user; do not answer it.
5. **Compare.** Start `bin/proto-compare <slug>` in the background and give the user the URL
   (`http://localhost:8765/`; stop any earlier compare server on that port first). The page shows
   time, tokens and estimated cost per target (from `bin/proto-stats`, API list prices in
   `harness/pricing.tsv`). Give the same table in your reply, summarise each target's
   `game/DONE.md` in 2–3 lines and flag any target with no `game/index.html`. No verdict on which
   is best unless the user asks.

## Adding targets to an existing run (only when the user asks)

`bin/proto-run --add <slug> <targets-file>` launches more targets on a run that already exists,
kept or not, with the brief that run was launched with (`runs/<slug>/brief.md`), so every target
gets the same thing. It refuses a label the run already has. Then wait and compare as in steps
4–5: targets kept earlier count as done, keep their frozen stats and are served from their
snapshot. Keeping the run again snapshots the new targets and leaves the earlier ones untouched.

## Keeping or discarding a run (only when the user asks)

- **Keep** ("garde-le", "conserve ce run"): `bin/proto-keep <slug> "<user's note, if any>"`.
  It freezes `stats.json`, copies each `game/` into `runs/<slug>/games/<label>/`, removes the
  implementer worktrees and branches, then commits the run in the `runs/` repository. The run
  stays viewable with `bin/proto-compare <slug>`.
- **Discard** ("jette", "nettoie"): `bin/proto-discard <slug>` removes the worktrees and the
  run folder. It refuses a kept run; never delete a kept run unless the user names it explicitly.
- **List kept runs**: `ls runs/*/KEPT` (date, note, then the harness commit at keep time).
- Never keep or discard on your own initiative.
- `runs/` is ignored by this repo and is a git repository of its own: kept runs are versioned
  there, never here. Do not track run content in this repo, not even on another branch — the
  implementers' worktrees share this repo's history and would be able to read earlier games.
- Paths in `launches.tsv` and `launch-<label>.json` are stored with `~` for the home directory.

Use `$ORCA_CLI_COMMAND` if set, else `orca-ide` — never bare `orca` (GNOME screen reader).
