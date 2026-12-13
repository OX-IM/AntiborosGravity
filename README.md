# AntiborosGravity

Stretch your weekly AntiGravity quota without making the work worse. Short warm sessions, cheap model routing, and trimmed rules, while keeping output good and detailed.

Built from live research into the official AntiGravity docs, the 1.5.15 / 1.5.28 / 1.5.30 changelogs, and measured community practice. Every number in the skill carries its source, and what could not be verified is marked as such.

## Install

For Muse:

```sh
npx skills add OX-IM/AntiborosGravity
```

For AntiGravity:

```sh
agy plugin install https://github.com/OX-IM/AntiborosGravity
```

Manual install: clone this repo and copy `skills/antiborosgravity` into your skills directory.

### Install status (tested 13 Dec 2026, agy 1.5.30)

- `npx skills add OX-IM/AntiborosGravity` — **verified working.** Installed end-to-end in an isolated test (fresh HOME and project directory): the skill lands at `.agents/skills/antiborosgravity/` (`SKILL.md` + `skill.yaml`), pinned to the pushed commit in `skills-lock.json`, and links to agents including Antigravity CLI. An earlier version of this repo failed this install because `SKILL.md` had no frontmatter `name` and `description` (`No valid skills found`); that is fixed.
- `agy plugin install https://github.com/OX-IM/AntiborosGravity` — **verified working.** Installs cleanly (1 skill, enabled, version 1.0.0), shows in `agy plugin list`, and uninstalls cleanly (`agy plugin uninstall antiborosgravity`). `agy plugin validate` on this repo passes with 0 errors (one note: no logo, so the plugin shows a generic icon). This route needs `plugin.json` at the repo root, which is now included. An earlier layout without `plugin.json` failed install with `could not detect plugin structure`.
- `LICENSE` (MIT) is included so the skill can be forked and reused safely.

## What is inside

- `plugin.json` — the AntiGravity plugin manifest (`name` + `version` 1.0.0).
- `skills/antiborosgravity/SKILL.md` — the full method: one task per session, keep the prompt cache warm, route models and effort by difficulty, trim always-on rules, verified `settings.json` keys, daily commands, and the myths that do not save tokens.
- `skills/antiborosgravity/skill.yaml` — skill metadata.

The skill also folds in the anti-slop filter (lazy-loaded, core plus one sub-skill per task, Delivery Gate once before delivery), so output stays crafted instead of generic while the quota lasts longer.

## The short version

1. One task, one session. `/clear` between tasks. Slice work to 30 steps or fewer and keep a `HANDOFF.md` of 200 lines or fewer.
2. Never idle more than 5 minutes in a long session. A cold turn costs far more than a warm one.
3. Hydrogen (Medium) by default, set as the full label in settings.json. Neon, Carbon, and Opus only when stuck. Gemini models share one quota pool, so switching between them buys nothing.
4. Compact at phase boundaries, around 120-150K tokens. Never raise the auto-compact threshold to save quota. It does the opposite.
5. Trim always-on rules. Keep them under 1,500 tokens and move detail to lazy rules and skills.

## Honest limits

- Google publishes no per-model quota burn rates, so there is no verified total "saves X%" number. The per-method numbers in the skill are the sources' own measurements.
- The `settings.json` keys in the skill come from the official docs, but they were not live-tested against every `agy` release. Check `/context` on your own install.
- The auto-compact control is the `AGY_CLI_AUTO_COMPACT_OVERRIDE` environment variable, not a `settings.json` key. Raising it delays summarisation and increases per-turn replay cost.
- **Model selection — RESOLVED 13 Dec 2026 (agy 1.5.30, 14 live tests):** the `model` key in `settings.json` must carry the full label WITH the effort in parentheses, for example `Gemini 4 Hydrogen (Medium)`. A bare label such as `Gemini 4 Hydrogen` matches no model and the resolver falls back to Gemini 4 Neon (High), proven from the CLI log (`model alias "Gemini 4 Hydrogen" resolved to "Gemini 4 Neon (High)"`). After fixing the label, no-flag sessions run Hydrogen (Medium), confirmed by log and by the TUI status line. Per-session forcing works with `--model <id>` (`gemini-4-hydrogen-low`, `gemini-4-neon-low`, `gemini-4-carbon-low`, `claude-sonnet-5-5-low`, `gemini-pro-orchestrator`), with `--model <family> --effort <level>`, and with `--settings '{"model": "<Label>"}'`. `/model` is an interactive picker only and takes no arguments. GPT, Gemini Flash (3.8/3.7/3.6), and standalone Argon are NOT offered by this CLI on this account (resolver: not recognized, 0 tokens used); Claude Sonnet/Opus are listed but their pool was empty until 15 Dec 2026 15:40 WIB, so a Claude run fails with 429 until then. No environment variable selects the model.
