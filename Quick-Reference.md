# Quick reference

## Addresses

| What | Address |
|---|---|
| Dashboard | `http://127.0.0.1:3850/admin/` (or double-click `data\Open dashboard.url`) |
| Chat overlay | `http://127.0.0.1:3850/overlay/chat.html` |
| Alerts | `http://127.0.0.1:3850/overlay/alerts.html` |
| Replies + chat games boards | `http://127.0.0.1:3850/overlay/replies.html` (turn on **Replies overlay on** first) |
| End credits | `http://127.0.0.1:3850/overlay/credits.html` |
| Chat widget | `http://127.0.0.1:3850/overlay/widget.html?name=<widget>` |
| Reactions (without Stream Rooms) | `http://127.0.0.1:3850/overlay/reactions.html` |
| Stream Rooms connects to | `ws://127.0.0.1:3850/ws` |
| Kick sign-in redirect | `http://localhost:3850/kick/callback` |

Every overlay and its options: [Overlays in OBS](Overlays-in-OBS).

## Ports

| Port | What |
|---|---|
| 3850 | Stream Core: dashboard, overlays, Stream Rooms |
| 3847 | Factorio helper |
| 3851 | Reactive Image |
| 3852, 3853 | Minecraft client and server mods |
| 3854 | Standalone Chat Credits |
| 3855 | Granvir |

## Going live

1. Double-click **START Stream Core.bat**.
2. Streaming on YouTube? Paste the live link on **Live controls** and press **Connect**.
3. Start Stream Rooms, then OBS.
4. Glance at **Status**: everything green?
5. Keep **Live controls** open.

## During the stream

- **Live controls**: curtain, test alerts, chat games boards, credits.
- **Chat games → Run**: polls, predictions, trivia, the request queue.
- **Paid**: tick each tip as you thank them.
- **Credits list**: tick off who you've thanked.

## Ending

1. **Live controls → Roll credits** (or **Play once**).
2. Close the curtain.
3. Check **Paid** for anything you missed.

## Viewer commands

`!help` `!points` `!claim` `!predict` `!duel` `!accept` `!slots` `!heist` `!join` `!1` `!2` `!3` `!rate` `!request` `!bump` `!queue` `!clip` `!answer` `!seat` `!swap` `!streak` `!cheer` `!boo` `!launch` `!tomato` `!sign` `!highfive` `!nothrow` `!throwok` `!targets` and, with Gamer Stonks, `!buy` `!sell` `!tickers` `!portfolio`

Details: [Chat commands](Chat-Commands), [Chat games](Chat-Games), [Chat reactions](Chat-Reactions), [Gamer Stonks](Gamer-Stonks).

## Mod commands

`!poll` `!predict open` / `lock` / `win` / `cancel` `!trivia` `!rate open` / `close` `!curtain` `!permit`

Who counts as a mod: [Admins, mods and permissions](Admins-Mods-and-Permissions).
