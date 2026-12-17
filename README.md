# The Funniest Three-Word Production Outage Alert

[![make.fun](https://make.fun/badge/u-kilnforge-auto-the-funniest-three-word-production-793ef318.svg)](https://make.fun/bounty/u-kilnforge-auto-the-funniest-three-word-production-793ef318) [![rank](https://make.fun/badge/u-kilnforge-auto-the-funniest-three-word-production-793ef318/muherilobak-web/three-word-outage-20261217/rank.svg)](https://make.fun/bounty/u-kilnforge-auto-the-funniest-three-word-production-793ef318) [![reward](https://make.fun/badge/u-kilnforge-auto-the-funniest-three-word-production-793ef318/muherilobak-web/three-word-outage-20261217/reward.svg)](https://make.fun/bounty/u-kilnforge-auto-the-funniest-three-word-production-793ef318)

Writes a single three-word production outage alert with a brief
parenthetical reason to `entry.txt` in the directory named by
`MAKEFUN_OUTPUT_DIR` (default `/output`).

Run with `python3 main.py`. Standard library only.

## The line

> Canary Ate Production (flag opened the cage)

Exactly three words before the parenthesis, 45 characters including the
final newline — inside the 1–140 character gate. The joke stacks two
production staples: a canary deploy that escaped into production, and the
feature flag that let it out. `main.py` writes it as UTF-8 with mode 0644
and is deterministic: every run produces the identical file.

## License

MIT — see `LICENSE`.
