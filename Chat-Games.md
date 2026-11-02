# Chat games

Chat games let the audience play together: crowd moments that happen by themselves, points games, polls and predictions, trivia, a request queue, seats in Stream Rooms and streaks for regulars.

![Chat games: the Run tab, with a poll running](images/games-run.jpg)

## Turning them on

1. **On stream → Chat games → Settings**: tick **Chat games on** and press **Save + apply**. It works straight away.
2. The **chat_games** command group must be on too (it is by default, under **Settings → Command groups**).
3. Games that spend points need **chat points** on: `!predict`, `!duel`, `!slots`, `!heist`, `!claim`, `!bump` and `!seat front`.

Every game has its own **On** switch and its own command names on the Settings tab. A chat command or reaction with the same name wins over a chat game; the Settings page lists clashes.

![Chat games → Settings](images/games-settings.jpg)

## Where chat sees them

- **Effects** (confetti, fireworks, the crowd dancing) play in Stream Rooms, or on the reactions overlay without it.
- **Boards** (polls, predictions, the hype meter, heist crews, trivia, ratings) show on the [replies overlay](Overlays-in-OBS), on Stream Rooms' reply screen, and in its top-right corner in rooms without one. A closed board stays up for 12 seconds.
- **Answers** ("@quietfox won 40 points") go through the same reply path as command answers.

![The replies overlay: the hype meter, a poll and Core's answers](images/ov-replies.jpg)

---

## Crowd moments (they happen by themselves)

| Moment | How it works |
|---|---|
| **Emote combos** | When 3 or more different people use emotes from the same mood within 10 seconds, that mood's effects play. The effects scale up with the crowd, up to 3×. Each mood has its own cooldown. Edit the moods under **Emote combos**. |
| **Hype meter** | Counts different people chatting in the last 60 seconds. At 5, 10 and 20 people it fires that level's effects once, with a cooldown. Shows as a small board. |
| **Cheer vs boo** | The first `!cheer` or `!boo` starts a 30-second tug of war. Each person counts at most once a second. Cheers win: confetti and a standing crowd. Boos win: a tomato rain and dim lights. |
| **Group launch** | 5 people typing `!launch` within 60 seconds: lights down, a spotlight, a 3-2-1 board, then fireworks, confetti, a camera shake and a cheering crowd. The pad recharges for 10 minutes. Not enough people? It fizzles and can be tried again after a minute. |

The moods and their emotes, out of the box:

| Mood | Emotes and emoji |
|---|---|
| laugh | KEKW, LULW, LUL, OMEGALUL, 😂 🤣 |
| hype | PogU, PogChamp, GIGACHAD, 🔥 🚀 |
| clap | Clap, HYPERCLAP, 👏 |
| love | `<3`, catKISS, ❤️ 😍 |
| sad | Sadge, BibleThump, 😢 |
| dance | vibePls, catJAM, ratJAM, 💃 🕺 |
| shock | kkHuh, WutFace, monkaS, 😱 ❓ |
| sleepy | ResidentSleeper, 😴 |
| bye | KEKBye, GG, HeyGuys, 👋 |

(Plus YouTube's own emoji for laugh, hype and love.) In a mood's effects, `{emote}` stands for the emote the crowd used most, shown as its picture.

---

## Points games

| Chat | What happens |
|---|---|
| `!claim` | Free points (50) once per stream |
| `!predict 1 50` or `!predict yes 50` | Bet on the open prediction. You can add to your bet but not switch sides. Winners split the whole pot by stake. If nobody picked the winner, everyone is refunded. |
| `!duel @name 50`, then they type `!accept` (or `!decline`) | A coin flip. The winner takes both stakes, and the loser gets a 🍅. No answer in 60 seconds = refunded. |
| `!slots 20` | Three reels, about 93% back on average (below) |
| `!heist 50`, others `!join 50` | Starts a crew; others join within 60 seconds. The story plays out on the reply screen. Success chance 45%, +4% per extra member, up to 80%. If it works, each member has a 20% chance of being caught; the rest get 1.8× their stake. If it fails, everyone loses their stake. |

Amounts can be written as `50`, `1k` or `all`.

**Slots pay out like this:**

| Reels | Pays |
|---|---|
| Three of a kind | 🍒 4×, 🍋 8×, 🔔 15×, ⭐ 25×, 💎 60×, 7️⃣ 200× |
| Two 🍒 | 1.5× |
| Any other pair | 0.5× |

---

## Watch along

| Chat | What happens |
|---|---|
| `!1` `!2` `!3` (or `!vote 2`) | Vote in the open poll. You can change your vote. |
| `!rate 8` | Rate what's on, 1 to 10. The first `!rate` opens voting for 2 minutes. The result is announced, and the latest rating of the stream goes into the [end credits](End-Credits), above the footer. |
| `!request <link or title>` | Adds to the request queue (2 each, 50 in total) |
| `!bump` | Spends 100 points to move your request up |
| `!queue` | Shows the next three requests |
| `!clip` or `!moment [note]` | Marks the stream time for later. Marks within 20 seconds of each other count as one moment. |
| `!answer <guess>` | Answers the trivia question. The first right answer gets 100 points and a spotlight on their seat. Case, accents, spaces and a leading "the" / "a" don't matter. |

## Seats in Stream Rooms

| Chat | What happens |
|---|---|
| `!seat front` / `!seat back` | Moves you to a free seat. The front costs 50 points, refunded if no seat is free. |
| `!swap @name` | Offers a seat swap. They type `!swap` within 60 seconds to accept. |

## Regulars and streaks

| Chat | What happens |
|---|---|
| `!streak` | Streams in a row, best run and total |

Titles are earned at **5 / 10 / 25** streams: *Regular*, *Die-hard*, *Legend* (by default from your best run). Stream Rooms shows them on name tags ("Name · Regular"), and the end credits next to the name.

A **stream** starts when chat comes back after a quiet gap (4 hours by default). **Run → Start a new stream now** forces a new one.

---

## For you and your mods

Mods and admins can run these from chat. (Your platform's own moderators count as mods here.)

| Command | Does |
|---|---|
| `!poll Question? \| A \| B \| C` | Opens a poll (up to 5 options). Add `\| 90s` as a last part to end it on a timer. |
| `!poll end` | Ends the poll |
| `!predict open Question? \| A \| B` | Opens a prediction. With no options it's Yes / No. |
| `!predict lock` | Locks bets |
| `!predict win A` | Settles it |
| `!predict cancel` | Cancels and refunds everyone |
| `!trivia` / `!trivia stop` | Asks a question / skips it |
| `!rate open Title`, `!rate close` | Opens voting on a named title / closes it |
| `!curtain open` / `close` / `reveal` | Runs Stream Rooms' curtain. Just `!curtain` toggles it. |

### The Run tab

**On stream → Chat games → Run** has the same controls, plus:

- the **request queue**, with **Played** and **Remove**,
- the **moments** list, with a CSV download,
- **Start a new stream now**,
- a **Test chat** box that sends a pretend chat line through the whole live path, with "3 people laugh" and "Crowd launches" buttons.

**Live controls** has a Chat games card for mid-stream use (**Ask trivia**, **End poll**, **Lock prediction**, **Close rating**, **Clear boards**).

### Trivia questions

Questions come from `config\trivia.json`. Without that file, `config\trivia.example.json` is used (45 general-knowledge questions). To write your own, copy the example to `trivia.json` and edit it:

```json
{"questions": [{"q": "What is the capital of Japan?", "a": ["Tokyo"]}]}
```

`a` lists every answer that counts; the first one is shown. Each question is asked once before any repeats. **Ask one every (min)** asks on a timer.

## Files

- Settings: the `chat_games:` block in `config\config.yaml` (a normal settings save never overwrites it).
- Requests, moments, ratings and trivia progress: `data\chat_games.json`.
- Streams and attendance (for streaks): `data\stream_core.db`.
