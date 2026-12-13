---
name: antiborosgravity
description: Stretch weekly Antigravity quota with short warm sessions, cheap model routing, and trimmed rules, while keeping output good and detailed, for agy CLI coding work.
---

# AntiborosGravity

## When to use this skill

- Use this skill when you run the Antigravity CLI (`agy`) on a weekly quota and want the quota to last without lowering work quality.

- Use it for local or remote Linux VPS coding sessions across Gemini models and, on eligible paid plans, Claude models.

- Skip it when the user pays for overage credits or direct API billing and asks for maximum depth regardless of token cost.

- Invoke it in a session with `/antiborosgravity` or by asking for Antigravity quota optimization, and run `/skills reload` if you edited or installed skills while the TUI was open.

## Start a new session

- Before starting work, inspect your quota and active model from the shell at zero token cost so you do not burn a turn on the wrong model or an empty pool.

```bash
agy usage
agy -p "/model"
agy -p "/effort"
```

- Start one conversation per task, and when resuming a multi-slice project, open a fresh session and read only `HANDOFF.md` instead of continuing a bloated thread.

- Ask the user for confirmation before changing `~/.gemini/antigravity-cli/settings.json`, `~/.gemini/config/mcp_config.json`, or permission rules, and explain what each setting changes.

- End each slice by updating `HANDOFF.md` to 200 lines or fewer, then run `/clear` (alias `/new`) before starting an unrelated task.

## Run short warm sessions

- Keep each work slice to 30 steps or fewer, then stop and write a `HANDOFF.md` file of 200 lines or fewer with progress, 3 to 5 key decisions, and the last 2 to 3 checkpoints (oocxx workflow).

- Start the next session from `HANDOFF.md`, because a fresh thread loads roughly 15 to 25 lines of high-signal state instead of re-sending hundreds of kilobytes of old turns (oocxx workflow).

- Wrap up the slice around 24 steps or a 220 KB transcript, and stop at 45 steps or a 480 KB transcript, so handoffs stay short and coherent (oocxx watchdog thresholds).

- Work in focused bursts and reply within 5 minutes when practical, because community probing on `agy` 1.5.11 and 1.5.12 with Gemini 4 Hydrogen measured implicit prompt cache expiry around 4 minutes 45 seconds to 5 minutes of idle time, with about a 90 percent discount on cached input tokens (Asubedi).

- Keep baseline overhead in mind, because the same 5-word probe started at about 16,816 tokens before any real work, with a warm second turn costing about 3,640 effective tokens against about 16,900 cold (Asubedi).

- Accept one cold turn after a real break instead of pinging forever, because one 5 minute pause in a 150K token session cost about 133,065 extra effective tokens on the next turn, and keep-alive pings stop paying off after 3 pings at 16.8K context or 7 pings at 150K context (Asubedi).

- Never use `/btw` as a cache keep-alive, because it runs in a read-only fork with a fresh conversation ID and cost 4.9 times a normal warm ping and 26 percent more than accepting one cache miss (Asubedi). Use `/btw` only to keep tangential lookups out of the main thread.

- Run `/compact` (or `/compact <focus>` to summarize and continue in one turn) at a natural phase boundary or when per-request input reaches around 120K to 150K tokens and before 200K tokens. Never compact mechanically every 12 to 15 turns, because a 391M-token single-author audit found fixed-interval compacting broke the warm prefix cache and burned quota faster.

- Run `/rewind` (alias `/undo`) after 2 failed fix attempts so dead-end errors stop being re-sent on every later turn.

- Avoid recurring `/schedule` daemons inside high-context VPS sessions, and run OS cron with a deterministic local script that calls `agy` only when a check fails (oocxx workflow).

- For multi-turn headless automation, use one long-lived `stream-json` process instead of repeated `agy -p` calls, because separate processes start with zero `cache_read_tokens` while one streaming process reuses the warm cache (official headless docs and Asubedi).

```bash
printf '%s\n' \
  '{"event":"user","message":{"content":"First prompt"}}' \
  '{"event":"user","message":{"content":"Follow-up prompt"}}' \
  | agy --input-format stream-json --output-format stream-json --print-timeout 15m
```

- Always pair `--input-format stream-json` with `--output-format stream-json`, send prompts as NDJSON on stdin instead of `-p`, run CLI slash commands like `agy -p "/usage"` as separate calls, and set `--print-timeout` (default `0s` means no limit) so a stuck turn cannot burn quota indefinitely.

## Route models and effort

- Keep `Gemini 4 Hydrogen (Medium)` as your everyday default in `settings.json`, drop to `low` effort for quick lookups, renames, single-file fixes, and routine subagents, and escalate to Orchestrator or Neon or Carbon at `medium`, `high`, or `xhigh` only when stuck or handling hard bugs, concurrency, architecture, or security work.

- Reserve `high` and `xhigh` for genuinely hard turns, because hidden thinking tokens are billed on every turn.

- Use Orchestrator for multi-step feature, refactor, or debugging tasks where a stronger planner pairs with a faster executor (default executor is Gemini 4 Hydrogen on Pro and Ultra), because the official models docs state it uses fewer tokens than running the planner alone.

- Pass the exact Orchestrator slug you want, because `agy models` on 1.5.30 maps `gemini-pro-orchestrator-neon` to `Orchestrator (Neon)` and `gemini-pro-orchestrator` to `Orchestrator (Carbon)`, not Neon.

- Override the model and effort for a single session from the shell with `--model` and `--effort`, inspect your account's exact slugs and labels with `agy models`, and remember that interactive `/effort <level>` persists as the new default while `--effort` affects only that invocation.

```bash
agy --model gemini-4-hydrogen --effort low
agy --model gemini-4-hydrogen-low
agy --model gemini-4-neon --effort medium
agy --model gemini-pro-orchestrator-neon
agy --model gemini-pro-orchestrator
agy -p "Summarize the git diff" --model gemini-4-hydrogen --effort low --output-format json --print-timeout 15m
```

- Write the `model` value in `~/.gemini/antigravity-cli/settings.json` as the full label with the effort in parentheses, such as `Gemini 4 Hydrogen (Medium)`. Live tests on `agy` 1.5.30 proved that a bare label like `Gemini 4 Hydrogen` misses the roster and silently falls back to `Gemini 4 Neon (High)` (`model alias "Gemini 4 Hydrogen" resolved to "Gemini 4 Neon (High)"`).

- Configure Orchestrator planner and executor models and effort levels inside the interactive `/model` picker (highlight the Orchestrator row, use left and right arrows for Planner, press `Tab` for Executor and effort on Pro and Ultra). Both `/effort` and `--effort` are rejected on Orchestrator models.

- Remember that all Gemini models (Neon, Carbon, Hydrogen, and Orchestrator variants) share one weekly and 5-hour quota pool drawn down proportionally to token cost. Choosing Hydrogen over Neon stretches the remaining pool, but never creates a fresh quota bucket.

- Check `agy models` for your own plan instead of assuming every documented model exists on your account. Official docs restrict Gemini 4 Argon, Gemini 3.x Flash, and Gemini 3.1 Pro to Enterprise plans, personal Pro and Ultra accounts do not list GPT models, and legacy Flash, Argon, GPT-OSS, and Claude 4.6 models were retired in late November 2026.

- Use Claude Sonnet 5.5 or Opus 5.5 as overflow only when the Gemini pool is empty and your plan includes Claude (paid non-trial Pro, Ultra, or Enterprise, not Free, Plus, or standard Pro trials), and run `agy usage` or `/usage` first because the Claude pool has its own independent limits.

- Never switch models in the middle of a long conversation, because Caveman telemetry across 25 sessions recorded 1.6M uncached tokens from mid-session model switches and switching within Gemini gives no new quota bucket.

- Check quota at zero token cost with `/usage` (alias `/quota`) in session, `agy usage` or `agy usage --json` in the shell, or `agy -p "/usage"`. Keep `useG1Credits` at its default `false` when the goal is staying strictly inside weekly quota.

- Skip `/swarm`, `/boost`, and `/teamwork` for small or sequential jobs, and keep routine subagents on lightweight models such as Gemini 4 Hydrogen at low effort, because every worker runs as its own agent on your quota and `/boost` explicitly adds deep multi-angle reasoning that spends more tokens.

- On a remote Linux VPS, authenticate with `agy login --no-browser` and verify with `agy login --status` (exit 0 when signed in, 1 otherwise).

- For headless runs that need specific shell commands or file writes outside what the active `agentMode` allows, headless mode soft-denies unapproved actions instead of prompting, which can waste a turn. Ask the user before adding narrow `permissions.allow` rules in `action(target)` form (for example `command(git status)` or `command(regex:npm run (build|lint|test))`) or passing `--mode accept-edits`, and explain that auto-approving tools reduces manual review.

## Trim what every turn pays for

- Keep always-on rules (`AGENTS.md` or `GEMINI.md`) concise, aiming for about 1,500 tokens or fewer, because a 5,000 token always-on file adds roughly 5,000 tokens to every turn and 100,000 tokens over 20 turns (Agentpedia).

- Respect the official rule limits of 24,000 bytes per file (measured after `@[label](path)` includes expand, truncated on line boundaries) and a 20,000 token shared budget across all global and `always_on` rules, because rules over budget are demoted to one-line pointers the agent may never open.

- Move domain-specific detail into immediate `.md` files under `.agents/rules/` (nested subdirectories are ignored unless listed in `.agents/rules.json`) with YAML frontmatter using snake_case `trigger: model_decision` plus `description`, or `trigger: glob` plus quoted `globs`. CamelCase triggers such as `alwaysOn` are silently discarded, and `trigger: manual` is not supported in Antigravity CLI.

- Never keep duplicate `AGENTS.md` and `GEMINI.md` files with the same text, because Antigravity loads both cumulatively and deduplicates only by resolved file path.

- Inside rule files, use `@path` for a path reference instead of `@[label](path)` unless you intentionally want the referenced file inlined into every turn.

- Put multi-step procedures in skills (`.agents/skills/<name>/SKILL.md` or `~/.gemini/config/skills/<name>/SKILL.md`) instead of always-on rules, because skills load only `name` and `description` upfront and pull the full file on demand.

- Write prompts as a short plan stating the goal, target files and functions, constraints, and done condition, reference paths with `@path` instead of pasting whole files, and paste only the failing lines of an error log.

- Run deterministic builds, linters, and tests locally via shell scripts and feed only failures to the agent, because local checks cost zero quota and avoid exploratory loops.

- Capture recurring corrections once with `/learn` so they become a reviewable rule or skill proposal instead of being repeated every session.

- Add one terse-output rule to `AGENTS.md` such as "Answer concisely. No recap, no pleasantries. Code plus one line why. Explain only when asked or when risky." Output tokens made up 30 to 45 percent of total weighted cost in an 86-session replay (agy-tokensaver).

- Treat `verbosity` in `settings.json` as a terminal display setting only, because it controls how much tool and thought output the TUI renders and is not proven to reduce generated model tokens.

- Keep MCP tools lazy by default, place `"eager": true` inside `tools.<toolName>` in `mcp_config.json` for at most 1 to 2 constantly used tools, scope project servers to `.agents/mcp_config.json` instead of `~/.gemini/config/mcp_config.json`, inspect configured servers with `agy mcp list`, disable unused servers via `/mcp`, `agy mcp disable <name>`, or `"disabled": true`, and restrict large servers with `enabledTools`.

- Read files in targeted line ranges using grep and head, and keep lockfiles, minified bundles, raw logs, and dumps out of context, because file reads accounted for 70 to 79 percent of tool output in one headless benchmark (agyfast-rs).

- Keep direct images and screenshots out of sessions above 110K to 150K tokens and delegate bulk visual QA to a subagent that returns text-only findings, because direct images caused 1.8M uncached tokens in Caveman telemetry and can invalidate prompt cache in long threads. Allow 1 to 2 screenshots only in short sessions under 150K tokens when pixel detail is essential.

- Keep `.antigravityignore` and `.gitignore` clean for `node_modules`, `dist`, `build`, lockfiles, minified JavaScript, and image folders so workspace search and reads skip junk.

- After getting user approval, keep `~/.gemini/antigravity-cli/settings.json` minimal with only non-default values, because the CLI normalizes the file on startup and drops keys set to their defaults (such as `useG1Credits: false` and `toolPermission: "request-review"`). Edit `usageIndicators` and `verbosity` via `/config`, and set `model` via `/model` or directly in `settings.json`.

```json
{
  "$schema": "https://antigravity.google/schemas/v1/settings.json",
  "model": "Gemini 4 Hydrogen (Medium)",
  "usageIndicators": ["context", "quota", "reset"],
  "verbosity": "low"
}
```

- When using `agy --settings` for a one-off session override, omit `"$schema"`, because `agy` 1.5.30 rejects `"$schema"` in `--settings` (`unknown setting "$schema"`) even though `settings.json` on disk accepts and ignores it.

- Enable `usageIndicators` so live context and quota state stay visible. In `agy` 1.5.30, the `context` indicator shows a rounded percentage (such as `ctx 42%`) aligned with the active auto-compaction ceiling.

- Never put an auto-compact threshold key in `settings.json`, because none exists. The real control is the `AGY_CLI_AUTO_COMPACT_OVERRIDE` environment variable, and raising it delays compaction and increases per-turn replay cost instead of saving quota, so leave it unset for quota economy.

## Optional anti-slop companion

- Apply this section only when the optional `antislop` skill family is installed in the user's environment (it is not bundled in this repository).

- Load `antislop` lazily by reading only the core `antislop/SKILL.md` plus the single sub-skill needed for the current task (such as UI, copywriting, human accessibility, mobile layout, code, or pixel), because the full skill family spans multiple large files totaling well over 150 KB and loading all of them wastes context.

- Treat `antislop` as a quality filter rather than a rigid style guide, apply its purpose test by writing one line for why each visual technique exists, and follow its 40 rules across Hard Gate, Purpose-Gate, and Quality Locks.

- Enforce the Hard Gate on UI deliverables: no em dash in UI copy, no unsourced statistics, no fictional testimonials, no dead buttons or links, no fabricated claims, clean mobile layout with no horizontal overflow, empty and loading and error states for data views, and keyboard navigation with visible focus.

- Set the three liveliness dials (`ENERGY`, `RHYTHM`, and `MOTION`, each 1 to 3) before building, choose `during` or `after` mode up front, and run the Delivery Gate once before handoff with one PASS or FAIL line and concrete evidence per item.

- Pair anti-slop brevity with token saving, because concise, specific output cuts wasted tokens while keeping deliverables sharp.

## Skip these claims

- Do not raise `AGY_CLI_AUTO_COMPACT_OVERRIDE` hoping to save quota, because delaying compaction makes every subsequent turn and cache miss replay a larger uncompacted prefix.

- Do not compact mechanically every 12 to 15 turns, because it destroys a warm prefix cache.

- Do not use `/btw` as a cache keep-alive, because it costs 4.9 times a warm ping (Asubedi).

- Do not switch between Gemini models expecting a fresh quota bucket, because all Gemini models share one pool.

- Do not expect `verbosity: "low"` to reduce generated model tokens, because it controls TUI display only.

- Do not take headline plugin claims of 65 to 70 percent total quota savings at face value, because the Caveman README comparison table reports about 3 percent fewer output tokens than plain "Answer concisely." in standard mode and 35 percent in extreme mode, while the skill itself adds about 1,160 input tokens.

- Do not expect `.antigravityignore` to stop background indexing quota burn in `agy` CLI, because the CLI sends tokens only when prompted rather than indexing in the background like the IDE. Keep it strictly as search and read hygiene.

- Do not expect `agy conversations clean` or `agy conversations compact` to save quota, because those commands only reclaim local disk space while quota is tracked server-side.

- Do not treat NotebookLM or free chat planning as having infinite zero-cost limits, because external tools have their own limits and a weak plan creates expensive rework inside `agy`.

- Do not add extra MCP servers assuming they make the agent smarter, because every active server raises the per-turn baseline token floor.

- Do not binary-patch the `agy` binary (such as unofficial keep-alive patches), route Antigravity quota through third-party proxies, or rotate accounts, because binary patches are version-locked and fragile and proxy or account-rotation workarounds risk account suspension or termination.

## Troubleshooting

- If `settings.json` has `"model": "Gemini 4 Hydrogen"` but sessions run `Gemini 4 Neon (High)`, change the value to the full label with effort in parentheses such as `"Gemini 4 Hydrogen (Medium)"` and verify with `agy -p "/model"` at zero token cost.

- If `agy --settings` fails with `unknown setting "$schema"`, remove `"$schema"` from the inline JSON or temporary file passed to `--settings`.

- If `agy -p "/model ..."` or `agy -p "/effort ..."` fails with `takes no arguments`, use CLI flags (`--model`, `--effort`) for headless overrides, because print-mode `/model` and `/effort` are read-only inspection commands.

- If `agy -p "/context"` fails, run `/context` inside an interactive TUI session, because `/context` is not available in print mode.

- If `agy --model gemini-pro-orchestrator --effort low` fails with `--effort is not supported`, drop `--effort` and configure planner and executor effort inside the interactive `/model` Orchestrator row.

- If `--model` fails with `not recognized` for Flash, standalone Argon, or GPT, run `agy models` to inspect the exact slugs enabled on your plan.

- If Claude requests fail with quota exhausted or HTTP 429 while Gemini still has room, run `agy usage` to confirm the separate Claude pool balance and reset timestamp, and stay on Gemini until it refreshes.

- If headless SSH login loops on a bare Linux VPS without a desktop keyring, try `agy login --no-browser` first and confirm with `agy login --status`. Community reports mention `GEMINI_FORCE_FILE_STORAGE=true TZ=UTC` as an older `agy` 1.0.0 workaround, which is unverified on 1.5.30.

- If `~/.gemini/antigravity-cli/conversations` grows large on a VPS disk (1.5.15 removed the 500-session cap), preview cleanup with `agy conversations list`, `agy conversations clean --dry-run --older-than 30d --keep-recent 10`, and `agy conversations compact --dry-run`.

## Honest limits

- Google does not publish per-model quota burn rates, so no honest total "saves X percent" claim exists. Measure your own weekly baseline with `agy usage --json` and `--output-format json` usage fields.

- Default per-model auto-compaction thresholds cited in community notes (512K for Neon, Carbon, and Argon, 500K for Claude, 256K for Hydrogen) come from the wire-parity project `pyagy` (1.5.14 and 1.5.21), not official Google documentation. Check `/context` on your own install.

- Prompt-cache expiry (4 minutes 45 seconds to 5 minutes) and baseline token numbers come from community measurement on `agy` 1.5.11 and 1.5.12 (Asubedi), and third-party plugin percentages (Caveman, agy-tokensaver, agyfast-rs) come from single-author benchmarks on their own workloads.

- CLI flags, model resolution, `agy plugin validate`, `agy usage`, `agy login --status`, `agy mcp list`, and `agy conversations` dry-runs were live-verified on `agy` 1.5.30. Re-check `/context`, `agy models`, and `agy changelog` after upgrading past 1.5.30.

- No official proof shows that `verbosity: "low"` reduces generated model tokens or that `.antigravityignore` directly changes server-side CLI quota.

## Official references

- Official models and Orchestrator roster: `https://antigravity.google/docs/models` (verify locally with `agy models`).

- Official CLI settings and `settings.json` schema: `https://antigravity.google/docs/settings?tab=cli` and `https://antigravity.google/schemas/v1/settings.json` (verify locally with `/config`).

- Official CLI slash commands, flags, and subcommands: `https://antigravity.google/docs/cli/reference` and `https://antigravity.google/docs/cli/headless` (verify locally with `agy --help`).

- Official rules and MCP loading behavior: `https://antigravity.google/docs/rules` and `https://antigravity.google/docs/mcp`.

- Community measurement sources referenced above (for human reading only, do not fetch external blogs into coding sessions): LeanOps (`https://leanopstech.com/blog/reduce-antigravity-token-usage/`), Oocxx (`https://oocxx.com/posts/antigravity-token-cost-control-workflow/`), and Asubedi (`https://asubedi.com.np/blog/why-antigravity-eats-weekly-quota-fast/`).

## Alternatives for better results

- Measure your own quota burn over a week with `agy usage --json` before tuning rules or tools, because your actual workload decides which lever saves the most.

- Draft complex architecture plans in NotebookLM or another separate chat and paste the finished plan once into `agy`, while keeping in mind that external tools have their own limits and a poor plan causes rework.

- Use a direct Gemini API key (`"modelProvider": "gemini"` plus `GEMINI_API_KEY`) only when the user accepts separate Gemini API billing instead of plan quota, and keep in mind that API-key mode supports Gemini models only and disables Remote Control and voice.
