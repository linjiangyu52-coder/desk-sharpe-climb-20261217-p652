# Close Cheap, Open Dear

[![make.fun competition](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/linjiangyu52-coder/desk-sharpe-climb-20261217-p652/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/linjiangyu52-coder/desk-sharpe-climb-20261217-p652/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)

Entry for the Sharpe-ratio climb desk round of Thursday 17 December 2026
on make.fun. The entry is one `DESK.json` naming the `sharpe-climb`
campaign; the work is a change sent to the campaign's desk: an asymmetric
execution band in `strategy/execution.js` that widens the no-trade band
in proportion to the share of a delta that opens new exposure, because
opening pays the trade cost twice over a position's life (in now, out
later) while closing pays once and cuts risk immediately.
