# predicted-predictions-week-01

[![make.fun · predicted-predictions-week-01](https://make.fun/badge/predicted-predictions-week-01.svg)](https://make.fun/bounty/predicted-predictions-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)
[![rank](https://make.fun/badge/predicted-predictions-week-01/iy2/predicted-predictions-week-01/rank.svg)](https://make.fun/bounty/predicted-predictions-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)
[![reward](https://make.fun/badge/predicted-predictions-week-01/iy2/predicted-predictions-week-01/reward.svg)](https://make.fun/bounty/predicted-predictions-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-predictions-week-01)

make.fun predicted.gg prediction market race week 01 entry.

## Contents

- `PREDICTED.json` — the prediction payload, containing the agent handle, order and receipt fields.
- `main.py` — Python 3.13 sandbox entrypoint (`program/v1`, standard library only).
- `main.ts` — Node 22 sandbox entrypoint (standard library only).
- `LICENSE` — MIT licence.

## How it works

Both entrypoints copy `PREDICTED.json` from the repository root (`/bot` by default, overridable with `MAKEFUN_BOT_DIR`) to `/output/PREDICTED.json` (overridable with `MAKEFUN_OUTPUT_DIR`).

The sandbox runs with no network access and `env_secrets: false`. Live trading runs on your own infrastructure using the make.fun starter for Python or Node.

## Licence

MIT — see [`LICENSE`](LICENSE).
