# Chat history and flags

Stream Core shows chat live without keeping it. This page covers keeping a record (Chat history), tidying it up, and the two kinds of flags: **red flags**, which keep trolls and spam bots off your stream, and **custom flags**, your own flags that can do almost anything.

## Chat history

### Turning it on

Tick **Save chat history** under **Settings → Points, permissions + chat → Chat history log**. From then on Core saves every line in `data\stream_core.db`.

- **Only for red-flagged chatters** keeps just their lines and nobody else's, if you want a record of trolls without saving everyone's chat.
- **Keep chat for … days** (0 = forever, the default): Core deletes older lines by itself every few hours. Red-flagged chatters' lines are kept.

### The Chat history page

**People → Chat history** shows the newest **200** messages that match your filters (it says when there are more):

- **Search**: words or a name,
- **Platform**,
- **🚩 only**: just red-flagged chatters' lines,
- the **flag menu** next to it: one custom flag's chatters only.

![People → Chat history](images/chat-history.jpg)

**Download CSV** saves *every* matching line, not just the 200 on screen. (Lines that start with `=`, `+`, `-` or `@` are made safe so a spreadsheet can't run them as formulas.)

Click a name to open that person's page ([Chat points and people](Chat-Points-and-People#users--points)). Their **Chat log** button brings you back here with only their lines; the **×** next to their name shows everyone again.

### Clearing history

**Clear history…** deletes saved lines:

1. Choose **every saved line**, or **only the lines the page's filters show** (a platform, a search, one person, a flag).
2. Optionally, **only lines older than** so many days.
3. **Keep red-flagged chatters' lines** is ticked by default; untick it to delete theirs too.
4. It tells you how many lines will go before you press **Delete**. **Download CSV first** saves exactly those lines.

![The Clear history box](images/clear-history-box.png)

Big clears also shrink the database file. Clearing **doesn't touch** points, people, streaks, end credits, the Paid list or your flag lists. **Check past chat** can only look through lines that are still saved.

---

## Red flags

**People → Red flags** keeps spam bots and trolls off your stream.

![People → Red flags](images/redflags.jpg)

Write the phrases you never want on stream, one per line. A chat line with one of them **red-flags its sender**, and from then on Core keeps that person off **every overlay and out of Stream Rooms**: no chat, reactions, commands, chat games, points, credits or alerts. In Stream Rooms they leave their seat and their lines leave the chat windows.

Their lines are still saved in Chat history (when it's on), marked 🚩. Their paid messages stay on the [Paid list](Paid-List), marked 🚩, but are never shown on stream.

### How phrases match

- One phrase per line. Upper and lower case don't matter.
- **Whole words only**: `ass` doesn't catch "class".
- `*` stands for any letters: `scam*` catches "scam", "scammer" and "scams".

### Working the list

- **Check past chat** reads the saved history and lists who already said a phrase before you added it. Nobody is flagged until you tick them and press **Red-flag ticked chatters**.
- **Flag a name by hand** at the bottom of the list, or press **Red-flag** on a person's page.
- **Unflag** takes someone off. An **Undo** button (or **Ctrl+Z**) shows for ten seconds, in case you hit the wrong row mid-stream.
- **Never flag moderators or the streamer** is on by default.

---

## Custom flags

Below the red flag, **🏷️ Custom flags** lets you make your own flags: "Giveaway entry", "Asked for help", "Backseating". Each has its own phrases and its own list of chatters, and you choose what happens when someone says one.

![A custom flag, opened](images/custom-flags.jpg)

### Making one

1. Press **Add a flag** and give it a name.
2. Write its **Phrases** (same rules as red flag phrases).
3. Tick what should happen (below).
4. Save. The flag is live straight away.

### What a flag can do

| Option | What happens |
|---|---|
| **On** | The flag is active |
| **Never flag moderators or the streamer** | Mods and you are skipped |
| **Save their chat in Chat history** | Every line they write from then on is saved, even with Save chat history off. Their lines show the flag's name 🏷️. |
| **Red-flag them too** | They also go on the red flag list, so they're kept off your stream |
| **Show an alert** | A "Chat flag" alert with your own words (`{name} said {phrase}!`). Give it a picture and sound on the [Alerts](Alerts) page like any other alert. `kinds=flag` (or `hide=flag`) on an alerts source picks where it shows. |
| **Answer them** | A Stream Core line on the chat and replies overlays (`@{name} you're in!`), the same way command answers show |
| **Points** | Give points, or take some away with a number below 0 |
| **Play a reaction** | From the Reactions page, free for them (its cooldown still applies) |
| **Run a command** | As if you typed it, with their name filled in: `!spawn zombie {user}`, or any Core or game command |
| **Tell game plugins and overlays** | So a game can do something of its own when the flag goes off |
| **Every time they say one, at most every … s** | Without it, everything happens once, the first time a chatter gets the flag |

**Placeholders** for the alert, answer and command:

| Placeholder | Becomes |
|---|---|
| `{name}` | Their display name |
| `{user}` | Their login |
| `{phrase}` | What matched |
| `{flag}` | The flag's name |
| `{message}` | Their whole line |

### The flag's list

Each flag lists its chatters with **Messages** (their saved lines), **Unflag** (with **Undo**) and how many times they said a phrase. **Check past chat** works per flag too; it only adds people to the list (alerts, answers, points, reactions and commands are for live chat only). Flag a name by hand with the menu next to **Flag** at the bottom of the red flag list.

### Example: a giveaway

Make a flag called **Giveaway entry** with the phrases `enter me` and `giveaway*`. Tick **Show an alert** with `{name} entered the giveaway!` and set **Answer them** to `@{name} you're in!`. Every chatter who types "enter me" lands on the flag's list, gets an alert and a reply, and at the end the flag's list is your list of entrants.

### Example: a game moment

Make a flag **Zombie time** with the phrase `send zombies`, tick **Every time they say one, at most every 60 s**, and **Run a command** `!spawn zombie {user}` (with the Minecraft plugin). Chat can now send a zombie once a minute each.
