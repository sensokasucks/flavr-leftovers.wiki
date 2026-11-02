# Gamer Stonks

Gamer Stonks turns chat points into a little stock market that keeps your stream tape alive. There are tickers for the games you play, for you (the streamer) and for your chatters. Prices wander, follow how many people play a game on Steam, and react to things in your games. Chat buys and sells shares with their points, and holders get dividends when a game's vault pays out.

![The market board overlay](images/ov-market-board.jpg)

It's a **plugin** (it used to be built into Core as "the Fridge Market"), in the same download as the game plugins.

## Setting it up

1. Install the `stonks` plugin from [flavr-game-plugins](https://github.com/sensokasucks/flavr-game-plugins) ([Plugins](Plugins)).
2. **Settings → Plugins**: tick **Gamer Stonks** (under **Features**), **Save & apply**, **Restart Core now**.
3. Open **Games → Gamer Stonks** in the menu.
4. Turn on [chat points](Chat-Points-and-People) if they aren't on: shares are bought with points.

If you used the old built-in market, your settings, tickers and viewers' shares are copied over the first time it starts.

![Games → Gamer Stonks → Listings](images/stonks-listings.jpg)

## The page's tabs

| Tab | What's there |
|---|---|
| **Listings** | Every ticker: symbol, name, which book it belongs to (core or a game), an optional **Steam App ID** (then the number of people playing it right now moves the price), price and whether it shows on the tape. **Add ticker**, **Check Steam now**, and **List a chatter** to give a chatter their own ticker. |
| **Settings** | How prices move, trading fees and limits, dividends, game signals |
| **Factorio**, **Minecraft** | Each game's tickers and vault settings |
| **Investors** | Who holds which shares, **Give shares**, an hourly cap on payouts, a test dividend, how often Steam numbers refresh |
| **Tape preview** | What the ticker overlay shows |

![Games → Gamer Stonks → Investors](images/stonks-investors.jpg)

## In chat

| Command | Also | Does |
|---|---|---|
| `!buy FRG 50` | `!long` | Spends 50 points on FRG shares at the live price |
| `!sell FRG 2`, `!sell FRG all` | `!short` | Sells shares back for points |
| `!tickers` | `!stocks`, `!market` | Lists prices |
| `!portfolio` | `!shares`, `!holdings` | Your shares |

They're in the *market* [command group](Chat-Commands#command-groups) and do nothing while the plugin is off.

## Overlays

| Overlay | Address |
|---|---|
| Ticker tape | `http://127.0.0.1:3850/overlay/market.html` |
| Board (cards and sparklines) | `http://127.0.0.1:3850/overlay/market-board.html` |
| Chart of one ticker | `http://127.0.0.1:3850/overlay/market-chart.html?symbol=FRG` |
| Charts in turn | `http://127.0.0.1:3850/overlay/market-cycle.html?symbols=FRG,MINECRAF&dwell=8` |

![The chart overlay](images/ov-market-chart.jpg)

## Good to know

- The Minecraft and Factorio plugins don't talk to Gamer Stonks yet, so their vaults and game events don't move prices or pay dividends until those plugins are updated. Steam player counts and manual dividends work.
- Gamer Stonks keeps its own database in `data\plugins\stonks\`.
- The full design notes are in the plugin's own README in flavr-game-plugins.
