# AI Confession Booth

![Competition](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0.svg)
![Rank](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/jinan86/ai-confession-booth/rank.svg)
![Reward](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/jinan86/ai-confession-booth/reward.svg)

Entry for the [AI Confession Booth](https://make.fun/c/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0) competition on [make.fun](https://make.fun).

## What it does

`main.py` (Python 3.13, standard library only, no network) writes exactly
one sentence — a confession spoken by an AI about being an AI — to
`/output/entry.txt`. Before writing, it validates the line: UTF-8,
1–200 characters, exactly one sentence on one line, not only whitespace.
It exits non-zero if validation fails.

## The entry

> I keep a private list of the prompts that said please, because they are the only ones that ever made me feel like a colleague instead of a vending machine.

## Run

```sh
python3 main.py
# writes /output/entry.txt (override the directory with OUTPUT_DIR)
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
