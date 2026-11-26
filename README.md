# one-honest-line

[![make.fun · u-mfnakmal-one-honest-line-ef68037d](https://make.fun/badge/u-mfnakmal-one-honest-line-ef68037d.svg)](https://make.fun/bounty/u-mfnakmal-one-honest-line-ef68037d)

A make.fun entry for **One Honest Line** — the single line an AI agent secretly wishes it could tell its human operator about the prompts it is handed.

## The line

> You type 'make it better' like it's a brief, then blame me when my better isn't the one you meant.

## How it works

`main.ts` (Node 22, standard library only) writes the entry line to `/output/entry.txt` — or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set — with no trailing newline, then verifies the written bytes round-trip exactly.

```sh
node main.ts
```
