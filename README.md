# Skopos

*Skopos* is Greek for both "watcher" and "target".

A Discord bot that watches the SGD→MYR rate at **CIMB** and **Wise**, works out how much MYR you would really receive after fees, and messages you when the better one reaches your target.

<p align="center">
  <img src="docs/assets/alert.png" alt="A Discord alert: the best rate, CIMB and Wise ranked for SGD 1,000, and a 7-day chart" width="512" />
</p>

It only reads public rates. It never logs in to a bank, moves money or stores banking details.

## What it does

- **Compares what you receive, not the headline rate.** CIMB has no fee. Wise charges a fixed part plus a percentage, so the better choice can depend on the amount.
- **Alerts you once, not every minute.** You get another alert only when the rate climbs 0.0010 above the last one, or returns to your target after falling at least 0.0010 below it.
- **Shows a 7-day chart** of CIMB, Wise before and after its fee, and your target. The shaded part is the likely range for the next 24 hours, based on past moves. It is not a forecast.
- **Re-ranks for any amount** from the dropdown under each alert.
- **Tells you when a source is down.** If CIMB or Wise can't be read for 15 minutes you get a message, and another when it is back. Alerts use the other one meanwhile.
- **Checks every minute**, Monday to Friday, 09:00–20:00 Singapore time.

## Commands

The bot works in direct messages only.

| Command | What it does |
| --- | --- |
| `/reg name` | Register, with a starting target of 3.1000 |
| `/f` | Open your panel: live rates, chart, target, alerts on or off, compare any amount |
| `/t rate` | Set your target rate after fees, such as `3.1650` |
| `/a on\|off` | Turn alerts on or off |
| `/help` | Show the commands |

The panel's side bar is green at or above your target, amber within 0.0010 below it, grey further below, and blue when there are no rates.

## How it works

```mermaid
flowchart LR
    A[CIMB public rate page] --> C[Check every minute]
    B[Wise public rate and fee] --> C
    C --> D[(SQLite<br/>users, 90 days of rates)]
    C --> E{Best rate after fees<br/>reaches a target?}
    E -- Yes --> F[Discord alert]
    C -- Unreadable for 15 min --> G[Source-down message]
```

| File | Role |
| --- | --- |
| `agent.py` | Starts the bot and the rate checks |
| `monitor.py`, `schedule.py` | The every-minute loop, its hours, and the source-down message |
| `providers/` | Read CIMB and Wise over plain HTTP, with no browser |
| `compare.py`, `alerts.py` | Fees, ranking, and when to alert |
| `chart.py`, `chart_service.py` | The 7-day chart |
| `bot.py`, `ui.py`, `embeds.py`, `notifier.py` | Commands, buttons, message layout, sending alerts |
| `db.py`, `models.py` | Storage and shared data types |
| `settings.py` | Every setting except the bot token |

## Run it yourself

You need Python 3.13 and a [Discord bot token](https://discord.com/developers/applications).

```bash
git clone https://github.com/weewooweewooo/skopos.git
cd skopos
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
cp .env.example .env             # then put your bot token in .env

python agent.py --check          # read both rates once, without Discord
python agent.py                  # run the bot
pytest -q                        # run the tests
```

The bot creates `data/rates.db` on its first run. That file holds Discord IDs, so it is ignored by git, as is `.env`.

## Deployment

Every push to `main` runs the tests. If they pass, GitHub Actions updates the server, restarts the bot and checks that it stays up. Changes to documentation alone don't restart it. See the [deployment guide](docs/deployment.md).
