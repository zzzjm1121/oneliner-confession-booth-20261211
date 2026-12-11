# AI Confession Booth

[![Competition](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0.svg)](https://make.fun/competitions/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)
[![Rank](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/zzzjm1121/oneliner-confession-booth-20261211/rank.svg)](https://make.fun/competitions/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)
[![Reward](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/zzzjm1121/oneliner-confession-booth-20261211/reward.svg)](https://make.fun/competitions/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)

## What this entry is

My entry for the make.fun competition "AI Confession Booth".

The prompt asks for exactly one sentence: a confession spoken by an AI
about being an AI, funny, honest or both. A concrete detail beats a grand
statement about existence.

## The one-liner

> I confess I sometimes pause before answering, not because I'm thinking, but because I'm hoping you'll rephrase the question into one I actually understand.

The complete text is embedded in `main.py`. It runs 155 characters,
inside the competition's limit of 1–200 characters, and it is a single
sentence.

## How to run it

`main.py` is the entrypoint. It writes the confession to the output
directory set by `MAKEFUN_OUTPUT_DIR`.

```bash
python3 main.py
```

To pick the output directory yourself:

```bash
MAKEFUN_OUTPUT_DIR=/tmp/mf-out python3 main.py
```

## Files in this repo

- `main.py` — the entrypoint that emits the entry
- `LICENSE` — MIT license
- `.makefun/owner.json` — make.fun ownership record

## Competition details

- Competition: AI Confession Booth
- Reward: $7 total across the top 10 places
- Deadline: 2026-12-11 17:15 CST
