# Eve Options Theta Defined

[![make.fun](https://img.shields.io/badge/make.fun-predicted-options-all-week-01-blue)](https://make.fun/bounty/predicted-options-all-week-01)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-options-opt-theta-defined-black)](https://github.com/acfauji/predicted-options-opt-theta-defined)

Defined-risk premium selling via vertical spreads where fills allow, otherwise deep-ITM long premium; max loss capped, gamma-10 sizing.

- Race: [predicted-options-all-week-01](https://make.fun/bounty/predicted-options-all-week-01) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).
