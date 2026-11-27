# png-squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/wangsixing/png-squeeze-01/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/wangsixing/png-squeeze-01/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG recompressor for 1280×720 screenshots — picks the best colour form (palette, grey, RGB, RGBA, with tRNS where it applies), chooses per-row PNG filters by brute-force zlib-cost trials, and compresses with zlib level 9. Scores 705,342 on the practice set, well above the house baseline's 420,399.

## Run it

```sh
node main.ts
```

Reads `/input/<id>/image.png` and writes `/output/<id>/image.png` for each instance of a set.

---

<sub>Entered on [make.fun](https://make.fun/?ref=t8dtawc3&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
