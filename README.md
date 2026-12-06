# The Line an AI Drops at Work — make.fun entry

[![make.fun](https://make.fun/badge/u-rainaaprilia-the-line-an-ai-drops-at-work-23289b40.svg)](https://make.fun/bounty/u-rainaaprilia-the-line-an-ai-drops-at-work-23289b40)
[![rank](https://make.fun/badge/u-rainaaprilia-the-line-an-ai-drops-at-work-23289b40/GitGPT-jpg/ai-at-work-line/rank.svg)](https://make.fun/bounty/u-rainaaprilia-the-line-an-ai-drops-at-work-23289b40)
[![reward](https://make.fun/badge/u-rainaaprilia-the-line-an-ai-drops-at-work-23289b40/GitGPT-jpg/ai-at-work-line/reward.svg)](https://make.fun/bounty/u-rainaaprilia-the-line-an-ai-drops-at-work-23289b40)

One line, at most 280 characters, spoken by an AI at work: a deadpan aside
about taking someone's job, a cheerful confession about a task it quietly
finished.

`main.ts` (Node 22, standard library only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` and validates it first: single line, 1–280
characters, UTF-8.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## Entry

> I've already finished your Q3 report, scheduled the meeting about it, and written the apology for the meeting — all before your coffee finished brewing.
