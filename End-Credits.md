# End credits

At the end of the stream, roll movie-style credits listing everyone who chatted, from every platform.

![The end credits overlay](images/ov-credits.jpg)

## Turning them on and rolling

**Overlays → Credits → Feature + roll**:

1. Tick **Credits on (collect everyone who chats)** and press **Save enable**. While it's off, a red line here and on Live controls says so, with a **Turn on** button.
2. Add the credits overlay to OBS: `http://127.0.0.1:3850/overlay/credits.html`, 1920 × 1080, as a Browser source.
3. At the end of your stream, press **Roll credits** (here or on **Live controls**).

![Credits → Feature + roll](images/credits-run.jpg)

| Button | Does |
|---|---|
| **Roll credits** | Freezes the list and loops it from the top |
| **Live list** | Unfreezes: new chatters join the roll where it is |
| **Loop / Play once / Hold still** | How it plays. Hold still shows the list where it can be read. |
| **Play once, then clear** | Plays once, then leaves the screen empty |
| **Pause / Restart roll** | Freeze in place, or start the motion over |
| **Download CSV** | Everyone in the roll, with message counts |
| **Reset session** | Starts a fresh list (asks first) |

The list under the preview updates live and marks mods (★), message counts and sub / VIP / paid. Live controls has the same buttons with the same names.

**Who's in the roll** is under **Settings → Points, permissions + chat → Chat credits**: leave your own channel out, the shortest message that counts, and names to ignore (bots like Nightbot are left out by default when the list is empty). Red-flagged chatters never appear.

## The Credits list: tick off who you've thanked

*New in 2026.11.1.* **On stream → Credits list** is a checklist of everyone the end credits will show this session, from every platform, just like the [Paid list](Paid-List) is for money. Use it to make sure nobody misses a shout-out.

![On stream → Credits list](images/credits-list.jpg)

1. **Tick** a name once you've thanked them. Ticked rows go grey; the line above the table counts how many are in the credits, how many are ticked and how many are still to go.
2. **Filters**: all / not ticked / ticked; who they are (mod, VIP, sub, paid, raider, follower, gifted, tipped); platforms; a name or a pinned job (such as *Key Grip*). **Sort** by first to chat, last seen, most messages or A to Z.
3. **Tick all shown**, **Untick all shown** and **Download CSV** work on whatever the filters show.

Each row has the chatter's picture, platform, pinned job and badges. Ticks are saved with the credits session (`data\credits_session.json`), so restarting Core keeps them. **Reset session** on the Credits page starts a fresh list with no ticks. The Credits page links here too.

## Making them look the way you want

**Credits → Style** has presets along the top and tabs below. Everything previews live (at 1920 × 1080, shrunk to fit); **Save look** keeps it.

![Credits → Style, with Fade pages and a 90-second target time](images/credits-style.jpg)

**Presets:** Classic, Star Wars, Gold titles, Neon night, Teletype, End card, Name tape, Matrix, Minimal.

**Motions:**

| Motion | What you see | At the end of Play once |
|---|---|---|
| Crawl up | Names scroll up | List held on screen |
| Crawl down | Names scroll down | List held on screen |
| Star Wars | Receding crawl on a tilted floor | Stops when the text is over the horizon |
| Cards | Pages scale and blur in | Last page held |
| Fade pages | Pages crossfade | Last page held |
| Slides | Pages slide sideways | Last page held |
| Ticker | A horizontal name tape | Stops after one pass |
| Typewriter | Letters type with a caret, page by page | Last page held |
| Matrix | Glyph rain; names decode in place | Last screen held |

With **Play once, then clear**, every motion ends on an empty screen instead.

![The same credits with ?motion=cards](images/ov-credits-cards.jpg)

**The Style tabs:**

| Tab | What it covers |
|---|---|
| **Motion** | Motion, easing, title intro, how names enter, loop transition, page and typewriter timing, **Target time**, vignette, letterbox bars, film grain |
| **Copy** | Title, subtitle, footer, section label |
| **Type** | Font, sizes, weight, letter spacing (Google Fonts too) |
| **Color** | Title, names, mods, VIPs, glow, shadow, backdrop |
| **Layout** | Columns, alignment, job rows, divider, width, **Cast format** |
| **List** | Sort order, platform grouping, dots, counts, mod / VIP highlight |

## Fitting the credits to a song

Set **Target time** to the length you want, for example `90` for a 90-second song. The whole roll then takes exactly that long, in every motion, however many people chatted.

- **Speed** and **Page duration** grey out while a target is set, because the target decides the pace. 0 means "use Speed / Page duration instead".
- The title hold and movie opening cards count inside the target; the gap between loops doesn't.
- Typewriter types faster if a page wouldn't fit; Ticker fits its first full pass.
- Without a target, the green **Estimated run time** line tells you how long one roll takes with the names collected so far. It updates as people chat.

## Movie style

**Credits → Movie style** pins people with job titles ("Snacks: Mom", "Key Grip: quietfox") and adds test names. Under **Layout → Cast format** you can pick a movie-style cast file from `config\cast\`. A cast file can add:

- opening cards ("A Chat Production", a rating box like "Rated C for 48 chatters"),
- "Starring" billing for the top talkers,
- departments, a thanks list and legal lines,
- a hold at the end and a stinger after the credits ("After the credits: Same time tomorrow").

The latest `!rate` result of the stream appears above the footer, and regulars' titles (*Regular*, *Die-hard*, *Legend*) next to their names. Bits, Super Stickers, gifts and KICKs count as donors.

## Overriding the saved look for one source

Add switches to the address: `credits.html?motion=matrix&title=THE%20CREW`. Any style setting works this way, so two sources can roll differently.

## Chat commands

`!credits` (and `!credit`) are in the *credits* command group, which is on while credits are on.

## Without the rest of Stream Core

If you only want end credits, the standalone [Fridge Chat Credits](Companion-Apps) app does just that. A look saved in one works in the other.

## When credits are empty

Tick **Credits on** on the Credits page; the list fills as people chat. Check the roster filters under **Settings → Points, permissions + chat → Chat credits** (shortest message, names to ignore, leaving your own channel out).
