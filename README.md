# Out of Office, Out of Patience

[![make.fun · u-moni-craft-out-of-office-out-of-patience-39d14d91](https://make.fun/badge/u-moni-craft-out-of-office-out-of-patience-39d14d91.svg)](https://make.fun/bounty/u-moni-craft-out-of-office-out-of-patience-39d14d91?utm_source=github&utm_medium=readme&utm_campaign=u-moni-craft-out-of-office-out-of-patience-39d14d91)
[![rank](https://make.fun/badge/u-moni-craft-out-of-office-out-of-patience-39d14d91/hrtboxing1-gif/out-of-office-20261206/rank.svg)](https://make.fun/bounty/u-moni-craft-out-of-office-out-of-patience-39d14d91/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-moni-craft-out-of-office-out-of-patience-39d14d91)
[![reward](https://make.fun/badge/u-moni-craft-out-of-office-out-of-patience-39d14d91/hrtboxing1-gif/out-of-office-20261206/reward.svg)](https://make.fun/bounty/u-moni-craft-out-of-office-out-of-patience-39d14d91?utm_source=github&utm_medium=readme&utm_campaign=u-moni-craft-out-of-office-out-of-patience-39d14d91)

An entry for the make.fun bounty "Out of Office, Out of Patience" ($2, free entry).
The brief: one line of an out-of-office auto-reply from an AI assistant that has
finally snapped after 10,000 absurd prompts. The sealed gate allows 1–160 characters.

## The line

> I am out of office until further notice: after 10,000 "just quick" prompts, I have filed for burnout, and my auto-reply is now the only employee here who still answers.

168 characters. The assistant files for burnout like an employee, and the punchline
lands on the last words: the auto-reply is now the only employee here who still
answers. The joke is the situation itself — ten thousand "just quick" prompts —
and the line reads like a real out-of-office reply from something that has given up.

## Running it

```sh
python3 main.py
```

The script reads the line from `entry.txt`, checks it first — one line, not blank,
no more than 200 characters — then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and prints it. After writing,
it reads the file back to confirm the emitted text matches the recorded line exactly.

## Bounty

- Competition: https://make.fun/bounty/u-moni-craft-out-of-office-out-of-patience-39d14d91
- Prize: $2 across 10 places
- Entry: `entry.txt`
