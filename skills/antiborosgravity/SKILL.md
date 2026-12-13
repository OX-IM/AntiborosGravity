---
name: antiborosgravity
description: Stretch weekly AntiGravity quota with short warm sessions, cheap model routing, and trimmed rules, while keeping output good and detailed, for agy CLI coding work.
---

# AntiborosGravity

## When to use this skill

- Use this skill when you run the AntiGravity CLI on a weekly quota and you want the quota to last without making the work worse.

- Use it for coding sessions on a Linux machine or a remote VPS, with Gemini models and Claude models.

- Skip it when the user pays for overage credits and asks for maximum quality at any cost.

## Run short warm sessions

- Start one conversation per task and run `/clear` between unrelated tasks, because every turn re-sends the whole conversation and a long session pays more on every turn.

- Keep each work slice to 30 steps or fewer, then stop and write a handoff file of 200 lines or fewer with the progress, 3 to 5 key decisions, and the last 2 to 3 checkpoints.

- Start the next session from that handoff file, because a fresh session loads about 15 to 25 lines of high-signal state instead of about 400 KB of history.

- Wrap up the slice when you pass 24 steps or a 220 KB transcript, and stop at 45 steps or a 480 KB transcript, because the handoff stays short only when you stop on time.

- Work in focused bursts and answer within 5 minutes when you can, because the prompt cache dies after about 4 minutes 45 seconds to 5 minutes of idle time and cached tokens carry about a 90 percent discount.

- Remember that even a short prompt starts at about 16,816 tokens, while a warm second turn costs about 3,640 effective tokens against about 16,900 cold.

- Accept one cold turn after a real break instead of pinging forever, because one 5 minute pause in a 150K token session costs about 133,065 extra effective tokens on the next message.

- Never use `/btw` as a keep-alive, because it costs 4.9 times a normal warm ping and 26 percent more than accepting one cache miss.

- Run `/compact` at a phase boundary or when per-request input approaches 150K to 200K tokens, and never compact on a fixed schedule every 12 to 15 turns, because mechanical compacting breaks the prefix cache and burns quota faster.

- Run `/rewind` after failed turns so the failed attempts stop being re-sent on every later turn.

- Use one long-lived stream-json process for headless work instead of repeated `agy -p` calls, because separate processes never share the cache and each one starts cold.

- Set `--print-timeout` on headless runs, for example `15m`, so a stuck turn cannot burn quota without a limit.

## Route models and effort

- Start every task on Gemini 4 Hydrogen at low effort and climb only when stuck, moving from low to medium to high and from Hydrogen to Orchestrator to Neon or Carbon.

- Keep medium as the default effort and reserve high and xhigh for hard bugs, architecture, and security work, because thinking tokens are billed on every turn.

- Use Orchestrator for multi-step work, with the planner on Neon and the executor on Hydrogen, because the docs claim it uses fewer tokens than running the planner alone.

- Set the model and effort for one session with `--model` plus `--effort`, check the plan with `agy models`, and change them in an interactive session with the `/model` picker and `/effort`.

```bash
agy --model gemini-4-hydrogen --effort low
agy --model gemini-4-neon --effort medium
agy --model gemini-4-hydrogen-low
agy --model gemini-pro-orchestrator
agy -p "..." --model gemini-4-hydrogen --effort low --output-format json
```

- Write the settings.json `model` value as the full label with the effort in parentheses, for example `Gemini 4 Hydrogen (Medium)`, because a bare label such as `Gemini 4 Hydrogen` matches no model and the resolver falls back to Gemini 4 Neon (High), which was proven from the CLI log on 13 Dec 2026.

- Remember that all Gemini models share one weekly pool drawn down at API prices, so switching from Neon to Hydrogen stretches the pool but never gives you a fresh quota bucket.

- Do not expect GPT, Gemini Flash, or standalone Argon in this CLI, because the resolver reports them as not recognized on this account and the model list shows 20 models without them.

- Switch to Claude only when the Gemini pool is empty, because Claude lives in a separate pool with its own limits, and check `/usage` first because the Claude pool can be empty while Gemini still has room.

- Never switch models in the middle of a long session, because a mid-session switch breaks the cache and buys no new Gemini quota.

- Check the pool with `/usage` in session or `agy usage` in the shell, and keep `useG1Credits` set to false when the goal is to stay inside the weekly quota.

- Skip `/swarm`, `/boost`, and `/teamwork` for small jobs and run subagents on Gemini 4 Hydrogen at low effort, because every worker is its own agent on your quota and swarm uses quota much faster than a single conversation.

- Never use `/boost` to save tokens, because it adds deep thinking and multi-angle exploration and costs more, not less.

- On a remote VPS, sign in with `agy login --no-browser` and check the sign-in with `agy login --status`, because a headless run cannot open a browser.

- Pre-allow safe actions in `settings.json` under `permissions.allow` before a headless run, because a headless run that needs permission is denied instead of prompted and the turn is wasted.

## Trim what every turn pays for

- Trim always-on rules to about 1,500 tokens, because a 5,000 token rules file costs about 5,000 tokens on every turn and about 100,000 tokens over 20 turns.

- Respect the hard caps of one rule file at 24,000 bytes and a 20,000 token shared budget for all global and always-on rules together, because files over the budget are demoted to a one-line pointer the agent may never open.

- Keep detail in `.agents/rules/*.md` with `trigger: model_decision` or `trigger: glob`, and spell triggers in snake_case, because camelCase `alwaysOn` is silently discarded.

- Never keep duplicate copies of AGENTS.md and GEMINI.md with the same content, because both files are sent on every turn.

- Put procedures in skills instead of rules, because only each skill name and short description load at turn start and the full playbook loads only on match.

- Write prompts as a short plan with the goal, the files and functions, the constraints, and the done condition, and name the exact file and line range with `@path` instead of pasting code.

- Paste only the failing lines of an error instead of the whole log, because pasted code stays in the conversation and is re-sent on every turn.

- Verify locally with deterministic scripts for builds, tests, and checks, and paste only the failures, because a script answers in seconds while an agent turn costs quota.

- Teach a correction once with `/learn` after a session where you fixed behaviour, because it distils the lesson into a reviewable proposal instead of making you re-teach it every session.

- Add one terse-output line to AGENTS.md such as "Answer concisely. No recap, no pleasantries. Code plus one line why.", because output tokens are 30 to 45 percent of the bill in one replay of 86 real sessions.

- Treat `verbosity` as a display setting only, because it changes how much thought and tool output the terminal shows and not how many tokens the model generates.

- Keep MCP lazy and set `"eager": true` for only 1 to 2 constantly used tools, because an eager tool sends its full schema on every turn.

- Disable MCP servers you do not need with `/mcp` or `"disabled": true`, and whitelist only the tools you list with `enabledTools`.

- Read files in ranges with grep and head, and never read lockfiles, logs, or dumps into the session, because file reads were 70 to 79 percent of tool output in one benchmark.

- Keep images out of sessions over 110K to 150K tokens and delegate visual checks to a subagent that returns text-only findings, because direct images cost tokens and break the cache.

- Allow 1 to 2 screenshots in sessions under 150K tokens when pixel accuracy matters, and keep them out of long sessions.

- Exclude junk from search and reads with `.antigravityignore` and `.gitignore` for node_modules, dist, build, lockfiles, minified JavaScript, and images.

- Store the settings below in `~/.gemini/antigravity-cli/settings.json` and edit them through `/config`, because the file keeps only non-default values.

```json
{
  "$schema": "https://antigravity.google/schemas/v1/settings.json",
  "model": "Gemini 4 Hydrogen (Medium)",
  "usageIndicators": ["context", "quota", "reset"],
  "useG1Credits": false,
  "toolPermission": "request-review",
  "agentMode": "accept-edits",
  "verbosity": "low"
}
```

- Never add an auto-compact key to settings.json, because no such key exists and the real control is the environment variable `AGY_CLI_AUTO_COMPACT_OVERRIDE`.

- Leave the auto-compact threshold at its default, because raising it delays compaction and costs more on every turn instead of saving quota.

- Set Orchestrator planner and executor effort through the `/model` Orchestrator row, because `/effort` does not apply to Orchestrator.

## Add anti-slop without paying much

- Load the antislop skill lazily and read only its core file plus one sub-skill for the task at hand, because the six antislop files total 152,086 bytes on disk and loading the whole family on every turn wastes quota.

- Treat antislop as a filter, not a style guide, because it stops generic AI output without prescribing colors, fonts, or layouts.

- Apply the purpose test to every visual technique by writing one line that says what the technique serves, and drop any technique whose only reason is that it looks like AI output or looks safe.

- Follow the 40 antislop rules in three tiers, with Hard Gate rules absolute, Purpose-Gate rules allowing a technique only with a written reason, and Quality Locks keeping the work consistent.

- Enforce the Hard Gate on every delivery, with no em dash in text, no statistics without a real source, no fictional testimonials, no dead buttons or links, no navbar links to nowhere, no fabricated claims, and a perfect mobile layout with no horizontal overflow.

- Require empty, loading, and error states for every view that shows data, and require keyboard navigation with a visible focus state.

- Set the three liveliness dials before building, with ENERGY, RHYTHM, and MOTION each from 1 to 3, and hold them from the first section to the last.

- Choose the antislop mode up front, with during the work so slop never appears, or after the work as an audit with a numbered findings list the user picks from.

- Run the Delivery Gate once before handing anything over, and report one PASS or FAIL line per item with concrete evidence such as which button was clicked and what it did.

- Remember that antislop and token saving share one cheap habit in short specific output, because terse output already captures most of the saving that output plugins claim.

## Skip these claims

- Do not believe that raising the auto-compact threshold saves quota, because it delays the summary and increases per-turn replay and cache-miss cost.

- Do not compact every 12 to 15 turns, because it breaks the prefix cache when the cache is warm.

- Do not use `/btw` as a keep-alive, because it costs 4.9 times a warm ping.

- Do not switch Gemini models to get fresh quota, because all Gemini models share one pool.

- Do not expect `verbosity` set to low to cut model tokens, because it only changes what the terminal displays.

- Do not trust plugin claims of 65 to 70 percent total quota savings, because the Caveman README table shows about 3 percent fewer output tokens than plain "Answer concisely." and 35 percent in its most extreme mode.

- Do not expect deleting old conversations to save quota, because conversation cleanup only frees disk space and quota is server-side.

- Do not treat NotebookLM planning as free with no limits, because it has its own separate free budget.

- Do not add more MCP servers to make the agent smarter, because each server raises the per-turn token floor.

- Say plainly what is not verified when the user asks, because exact per-model quota burn rates are not published by Google, the default compaction thresholds come from a wire-parity project and not from official docs, and third-party plugin percentages come from single-author benchmarks.

- Re-check `/context` and `agy changelog` after upgrading past 1.5.30, because the thresholds above were checked on 1.5.30.

- Measure your own usage over a week with `agy usage --json` and `/usage` when the user asks for exact numbers, because no public source can give them.

## Available connectors

- [Instabox](~/workspace/custom-connectors/custom.instabox/CONNECTOR.md) for running `agy` commands on a remote Linux VPS.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [AntiGravity models](https://www.agy.dev/docs/models) for the current model roster, effort levels, and Orchestrator roles. Carry the model names and effort levels into the session and verify them with `agy models`.

- [AntiGravity CLI settings](https://www.agy.dev/docs/cli/settings) for the verified settings.json keys. Carry the key names into the session and verify them with `/config`.

- [LeanOps token guide](https://leanopstech.com/blog/reduce-antigravity-token-usage/) for session handling, compact, rewind, and MCP costs. Carry the command names into the session and verify them in `/context`.

- [Oocxx cost control workflow](https://oocxx.com/posts/antigravity-token-cost-control-workflow/) for the 30 step slice and handoff file workflow. Carry the slice limits into the session and verify them against `/usage`.

- [Asubedi cache cliff](https://asubedi.com.np/blog/why-antigravity-eats-weekly-quota-fast/) for the measured 5 minute cache cliff. Carry the idle limits into the session and verify them against `/usage`.

## Alternatives for better results

- Measure your own quota burn over a week with `agy usage --json` before changing anything, because your workload decides which lever matters most.

- Draft a hard plan in NotebookLM or another free chat and paste it once, because a good plan costs zero AntiGravity tokens and a bad plan costs more in rework than it saved.

- Use a Gemini API key with `modelProvider` set to gemini only when the user accepts a separate API bill, because it bypasses plan quota entirely and bills the API account instead of saving tokens.
