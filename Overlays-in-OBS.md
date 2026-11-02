# Overlays in OBS

Everything Stream Core shows on stream is a small web page called an **overlay**. You add each overlay to OBS or XSplit once, as its own source, and from then on it updates by itself. They all have a see-through background, so only the chat or the alert shows over your scene.

## Getting the address

**Overlays → Sources & overlays** lists every overlay with its address and a **Copy** button (it shows **Copied ✓**).

![Overlays → Sources & overlays](images/sources.jpg)

## Adding it to OBS

1. In OBS, under **Sources**, click **+** and choose **Browser**.
2. Give it a name ("Chat") and click **OK**.
3. Paste the address into **URL**.
4. Set **Width** and **Height**: for chat try 500 × 700; for alerts, credits, replies and reactions use 1920 × 1080.
5. Click **OK**.

**XSplit:** **Add Source → Webpage**, paste the address, and set it to transparent.

> **Tip:** use one source per overlay so you can place and size each one on its own. You can add the same overlay more than once, with different switches in each address.

## Customise: building an address with switches

Most overlays take **switches** in their address: which platforms the chat shows, the skin, how long messages stay, which alerts a source shows. You don't need to remember them. Press **Customise** on the overlay's row:

- a panel opens with one control per switch,
- as you change them, the address at the bottom rewrites itself,
- **Copy** puts it on the clipboard and **Preview** shows the result right there,
- **Reset switches** goes back to the defaults.

![Customise on the alerts overlay](images/sources-customise.jpg)

**Nothing is saved in Core: the address *is* the setting.** That's how two sources of the same overlay can look different. Settings the overlay reads from Core's config (how long an alert stays, whether the replies overlay is on) sit on the same panel with a **Save settings** button, and links lead to the overlay's own pages (the chat look, the alerts tests, the credits editor).

Switches go after a `?`, joined with `&`: `chat.html?platform=twitch&hide=30`.

## Every overlay

All addresses start with `http://127.0.0.1:3850`.

| Overlay | Address | What it shows | More |
|---|---|---|---|
| **Chat overlay** | `/overlay/chat.html` | Chat from every platform | [Chat overlay look](Chat-Overlay-Look) |
| **Stream alerts overlay** | `/overlay/alerts.html` | Follows, subs, tips and the rest | [Alerts](Alerts) |
| **Replies + boards overlay** | `/overlay/replies.html` | Core's answers to commands; polls, predictions, the hype meter, trivia | Below |
| **End credits overlay** | `/overlay/credits.html` | The credits roll | [End credits](End-Credits) |
| **Chat widget** | `/overlay/widget.html?name=<widget>` | A StreamElements or Streamlabs widget you imported | [Chat widgets](Chat-Widgets) |
| **Chat reactions (fallback)** | `/overlay/reactions.html` | Reactions, when Stream Rooms isn't running | [Chat reactions](Chat-Reactions#the-reactions-overlay-without-stream-rooms) |
| **Metrics overlay** | `/overlay/overlay.html` | Viewers, chat per minute, power level; Minecraft health, food, XP, inventory with the Minecraft plugin | Below |
| Gamer Stonks | `/overlay/market.html`, `market-board.html`, `market-chart.html`, `market-cycle.html` | The points market | [Gamer Stonks](Gamer-Stonks) |
| OpenTTD | `/overlay/openttd.html`, `openttd-ticker.html` | Companies and a ticker (OpenTTD plugin) | [Game integrations](Game-Integrations) |
| Factorio | `http://127.0.0.1:3847/…` | Served by the Factorio helper | [Game integrations](Game-Integrations) |
| Chat Credits (standalone) | `http://127.0.0.1:3854/` | Only if you use the separate app | [Companion apps](Companion-Apps) |

### Replies + boards overlay

Core doesn't post its answers into your platform chat, so this is where viewers read them ("@quietfox: you have 175 points"), along with the chat games boards.

- It's **off until you turn it on**: tick **Replies overlay on** in its **Customise** panel and press **Save settings**.
- `replies=0` shows boards only; `boards=0` shows replies only.
- `force=1` shows it even when replies are off in the config.

![The replies overlay: the hype meter, a poll and Core's answers](images/ov-replies.jpg)

### Metrics overlay

- `show=` / `hide=` pick which modules show (viewers, chat per minute, power, and with the Minecraft plugin health, food, XP, deaths, armour, inventory).
- **Inventory flash (seconds)** on its Customise panel: how long the Minecraft inventory shows.

## Checking an overlay

Open an overlay's address in a normal browser tab. A small line in the corner says what it sees: whether Core answers, which chat platforms are connected, the platform filter in the address (a misspelt one like `?platform=twich` is ignored, with a note) and how many messages came in.

- The line never shows inside OBS or XSplit.
- `hint=0` hides it in a browser too; `hint=1` shows it in OBS as well.

## Good to know

- **Twitch** asks for its chat to be kept apart from other platforms' chat. One chat overlay per platform (`?platform=twitch`, `?platform=kick`...) does that.
- **Sounds** (alerts, chat) play inside OBS and XSplit without any click. A normal browser tab needs one click on the page first.
- **Overlays reconnect by themselves** when Core restarts. If one stays blank, right-click the source in OBS → **Refresh**.
- Overlays only work on the PC that runs Core (`127.0.0.1`). See [Safety](Safety) for LAN mode.

## When an overlay is blank

1. Is Core running (the black window)?
2. Is the address right? Paste it into a browser tab and read the corner line.
3. Is the source's background transparent, and big enough?
4. Right-click the source → **Refresh**.
5. Chat is empty until someone chats; add `preview=1` to see made-up chatters.
