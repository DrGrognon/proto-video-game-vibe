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
   (`http://localhost:8765/`). Summarise each target's `game/DONE.md` in 2–3 lines and flag any
   target with no `game/index.html`. No verdict on which is best unless the user asks.

Use `$ORCA_CLI_COMMAND` if set, else `orca-ide` — never bare `orca` (GNOME screen reader).
