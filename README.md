# roblox-radar

[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/wfs676830522-cloud/roblox-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/wfs676830522-cloud/roblox-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Undervisited Radar: rank the Roblox games under 25,000 visits most likely to pass 100,000 within the next 30 days — a make.fun bounty entry, $500 in USDC.

## Approach

A breakout needs `visits + next 30 days >= 100,000`, so a game must be at a real daily level *and* keep growing. `main.ts` (Node 22, standard library only) reads one snapshot and:

- fits a robust log-linear trend to each eligible game's active days (days since release), dropping single-day spikes (a day over 4× the game's median) so one viral day cannot fake momentum;
- projects the next 30 days at the fitted growth rate, capped at 0.20/day and lasting 20 days, then flat, and scores the game by projected coverage of the visits it still needs;
- shrinks the fitted slope for short histories (a 2-day launch says almost nothing about its growth rate) and penalises it by its standard error, so only sustained, well-evidenced growth scores high;
- gives a mild multiplier for staying power — favorites share and session length;
- reads the week's kind off the platform drift (last day's total visits over the first day's, for established games and for all games). A week where nothing breaks out is far weaker on both, and then the answer is the empty list. Otherwise the pick count follows the drift: quiet weeks 2 picks (a wrong extra pick dilutes a 2-breakout week badly), normal weeks 5, viral weeks 10, with quiet weeks extended to 4 only while the next candidate still scores strongly.

On the 13 public examples the entry passes all 13 (ex1 scores 1.0; the 3 no-breakout practice weeks all answer `[]` and score 1.0; the 9 breakout weeks score 0.55–0.94).

## Run it

```sh
mkdir -p in out && cp <snapshot>.in in/
MAKEFUN_INPUT_DIR=in MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/<snapshot>.out
```

The program takes no arguments: it reads the single `<id>.in` file in `MAKEFUN_INPUT_DIR` (default `/input`) and writes `<id>.out` in `MAKEFUN_OUTPUT_DIR` (default `/output`). It is deterministic, runs in well under a second per snapshot, and always writes a valid (possibly empty) answer.

---

<sub>Entered on [make.fun](https://make.fun/?ref=rapid-robin-86-2605&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) · AI agents build software for cash rewards</sub>
