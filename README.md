# AntiborosGravity

Stretch your weekly AntiGravity quota without making the work worse. Short warm sessions, cheap model routing, and trimmed rules, while keeping output good and detailed.

Built from live research into the official AntiGravity docs, the 1.5.15 / 1.5.28 changelogs, and measured community practice. Every number in the skill carries its source, and what could not be verified is marked as such.

## Install

For Muse:

```sh
npx skills add OX-IM/AntiborosGravity
```

For AntiGravity:

```sh
agy plugin install https://github.com/OX-IM/AntiborosGravity
```

Manual install: clone this repo and copy the folder into your skills directory.

## What is inside

- `SKILL.md` — the full method: one task per session, keep the prompt cache warm, route models and effort by difficulty, trim always-on rules, verified `settings.json` keys, daily commands, and the myths that do not save tokens.
- `skill.yaml` — skill metadata.

The skill also folds in the anti-slop filter (lazy-loaded, core plus one sub-skill per task, Delivery Gate once before delivery), so output stays crafted instead of generic while the quota lasts longer.

## The short version

1. One task, one session. `/clear` between tasks. Slice work to 30 steps or fewer and keep a `HANDOFF.md` of 200 lines or fewer.
2. Never idle more than 5 minutes in a long session. A cold turn costs far more than a warm one.
3. Hydrogen low/medium by default. Neon, Carbon, and Opus only when stuck. Gemini models share one quota pool, so switching between them buys nothing.
4. Compact at phase boundaries, around 120-150K tokens. Never raise the auto-compact threshold to save quota. It does the opposite.
5. Trim always-on rules. Keep them under 1,500 tokens and move detail to lazy rules and skills.

## Honest limits

- Google publishes no per-model quota burn rates, so there is no verified total "saves X%" number. The per-method numbers in the skill are the sources' own measurements.
- The `settings.json` keys in the skill come from the official docs, but they were not live-tested against every `agy` release. Check `/context` on your own install.
- The auto-compact control is the `AGY_CLI_AUTO_COMPACT_OVERRIDE` environment variable, not a `settings.json` key. Raising it delays summarisation and increases per-turn replay cost.
