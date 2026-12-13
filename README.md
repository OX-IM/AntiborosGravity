# AntiborosGravity

Stretch your weekly Antigravity CLI (`agy`) quota without lowering work quality. Short warm sessions, intentional model and effort routing, trimmed always-on rules, and verified CLI workflows.

Built from the official Antigravity docs, live checks on `agy` 1.5.30 (plus 1.5.15 / 1.5.28 / 1.5.29 / 1.5.30 changelogs), and measured community practice. Community numbers name their source, and unverified areas are stated plainly.

## Install

### Agent Skills CLI (Antigravity CLI, Cursor, Codex, Claude Code, and other agents)

```sh
npx skills add OX-IM/AntiborosGravity
```

Add `-g` for a global user install instead of the current project.

### Antigravity plugin manager (global)

```sh
agy plugin install https://github.com/OX-IM/AntiborosGravity
```

### Manual install

Clone this repository and copy `skills/antiborosgravity` into:

- `.agents/skills/antiborosgravity` (project scope), or
- `~/.gemini/config/skills/antiborosgravity` (global scope).

### Verified install status (`agy` 1.5.30)

- `npx skills add <path-or-repo> -y`: verified end-to-end in an isolated temporary `HOME` and project directory. Installs `SKILL.md` and `skill.yaml` into `.agents/skills/antiborosgravity/` (and pins the commit in `skills-lock.json` for GitHub installs).
- `agy plugin install <path-or-url>`: verified end-to-end in an isolated temporary `HOME` (1 skill installed, enabled, version 1.0.0, visible in `agy plugin list`, clean removal with `agy plugin uninstall antiborosgravity`).
- `agy plugin validate --strict`: passes with 0 errors and 0 warnings (1 note: no logo file configured, so Antigravity displays a generic icon).
- `LICENSE` (MIT) is included at the repository root.

## What is inside

- `plugin.json`: Antigravity plugin manifest (`$schema`, metadata, version 1.0.0).
- `skills/antiborosgravity/SKILL.md`: the full playbook covering new-session setup, warm short sessions, verified model/effort routing, trimmed rules and MCP hygiene, safe `settings.json` defaults, myths to skip, troubleshooting, and honest limits.
- `skills/antiborosgravity/skill.yaml`: skill metadata aligned with `SKILL.md`.
- `AUDIT.md`: audit log of verified checks, fixes, additions, and remaining limits.

If you also use the optional `antislop` skill family (not bundled in this repo), `SKILL.md` explains how to load it lazily (core plus one task-specific sub-skill) so output stays sharp without bloating context.

## How to use in a new session

1. Check quota and active model from the shell at zero token cost:
   ```sh
   agy usage
   agy -p "/model"
   agy -p "/effort"
   ```
2. Start one conversation per task. If continuing multi-slice work, read only `HANDOFF.md` (200 lines or fewer) in a fresh session instead of continuing a long thread.
3. Invoke `/antiborosgravity` when you want the agent to apply or audit quota-saving setup, or run `/skills reload` after updating skills in an open session.
4. Work in focused bursts (reply within 5 minutes when practical to keep the prompt cache warm), keep slices to 30 steps or fewer, update `HANDOFF.md`, and `/clear` before unrelated tasks.

## The short version

1. One task, one session. `/clear` between unrelated tasks. Slice work to 30 steps or fewer and keep `HANDOFF.md` to 200 lines or fewer.
2. Avoid idling over 5 minutes in a long session. A cold turn costs far more than a warm one, and never use `/btw` as a keep-alive.
3. Default to `Gemini 4 Hydrogen (Medium)` (set as the full label in `settings.json`). Drop to `low` for small fixes and routine subagents; escalate to Orchestrator (`gemini-pro-orchestrator-neon` for Neon planner, `gemini-pro-orchestrator` for Carbon planner) or Neon/Carbon only when stuck. Gemini models share one price-weighted pool: cheaper models stretch the pool, but switching within Gemini never creates a fresh bucket.
4. Compact at phase boundaries around 120K to 150K tokens (and before 200K). Never compact mechanically every 12 to 15 turns, and never raise `AGY_CLI_AUTO_COMPACT_OVERRIDE` to save quota (it increases per-turn cost).
5. Trim always-on rules under 1,500 tokens, keep MCP lazy, and move procedures to lazy rules (`.agents/rules/*.md`) and skills.

## Verified CLI notes and troubleshooting (`agy` 1.5.30)

- **Full label required in `settings.json`:** `"model": "Gemini 4 Hydrogen (Medium)"` works; a bare label like `"Gemini 4 Hydrogen"` silently falls back to `Gemini 4 Neon (High)` (`model alias "Gemini 4 Hydrogen" resolved to "Gemini 4 Neon (High)"`, verified from CLI log).
- **Per-session model flags:** `--model gemini-4-hydrogen --effort low`, `--model gemini-4-hydrogen-low`, `--model gemini-4-neon --effort medium`, `--model gemini-pro-orchestrator-neon` (`Orchestrator (Neon)`), `--model gemini-pro-orchestrator` (`Orchestrator (Carbon)`), and `--settings '{"model":"Gemini 4 Hydrogen (Medium)"}'` are all live-verified via zero-token `agy -p "/model"`.
- **`--settings` rejects `$schema`:** `settings.json` on disk accepts and ignores `"$schema"`, but passing `"$schema"` via `--settings` fails with `unknown setting "$schema"`.
- **Orchestrator effort:** both `/effort` and `--effort` fail on Orchestrator models. Configure Orchestrator planner and executor effort inside the interactive `/model` picker (`Tab` for executor on Pro/Ultra).
- **Print-mode slash commands:** `agy -p "/usage"`, `agy -p "/model"`, and `agy -p "/effort"` run at zero token cost (`total_tokens: 0`) and reject arguments; `/context` is interactive-only and errors in print mode.
- **Model availability is plan-dependent:** official docs restrict Gemini 4 Argon, Gemini 3.x Flash, and Gemini 3.1 Pro to Enterprise plans, and Claude Sonnet/Opus 5.5 to paid non-trial Pro, Ultra, and Enterprise plans in a separate pool. Run `agy models` and `agy usage` to inspect your own roster and pool balances.
- **No documented environment variable** selects the model.

## Honest limits

- Google publishes no per-model quota burn rates, so there is no verified total "saves X%" claim. Measure your own baseline with `agy usage --json` and `--output-format json` usage fields.
- Default per-model auto-compaction thresholds (512K Neon/Carbon/Argon, 500K Claude, 256K Hydrogen) come from the wire-parity project `pyagy` (1.5.14/1.5.21), not official Google docs. Check `/context` on your own install.
- Prompt-cache expiry (4m45s to 5m00s) and token-baseline numbers come from community measurement on `agy` 1.5.11/1.5.12 (Asubedi), and third-party plugin percentages (Caveman, agy-tokensaver, agyfast-rs) come from single-author benchmarks.
- `verbosity: "low"` is a TUI display setting with no proof that it reduces generated model tokens, and `.antigravityignore` has no verified direct effect on server-side CLI quota (search/read hygiene only).
- `AGY_CLI_AUTO_COMPACT_OVERRIDE` is an environment variable (not a `settings.json` key) that trades higher per-turn cost for longer uncompacted context.
