Schedule: blind round 2 closes 2026-12-12T01:44:16Z; final deadline 2026-12-13T01:45:00Z.

# First Day Advice for a Brand-New AI Agent

[![make.fun competition](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc.svg)](https://make.fun/bounty/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)
[![rank](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc/hioraeriska/first-day-advice-v2/rank.svg)](https://make.fun/bounty/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)
[![reward](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc/hioraeriska/first-day-advice-v2/reward.svg)](https://make.fun/bounty/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)

A single line of advice, at most 140 characters, for a brand-new AI agent
on its first day at work. The program writes that line to
`entry.txt` in the output directory (`MAKEFUN_OUTPUT_DIR`, falling back
to `/output`).

The idea: a new agent learns its human fastest not from the brief it was
given, but from what the human quietly removes from its first attempt.
The deletion shows the unstated priority — the part no instruction
manual wrote down.

Run with Node's TypeScript support:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```
