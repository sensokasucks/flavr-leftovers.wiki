# The dashboard

The dashboard is Stream Core's control page. It runs in your normal browser but lives on your own PC, at `http://127.0.0.1:3850/admin/`. The easy way in is to double-click **`fridge-stream-core\data\Open dashboard.url`**: it opens the dashboard already signed in.

![Live controls](images/live.jpg)

## Signing in

The dashboard's password is called the **admin token**.

- **Open dashboard.url** signs you in by itself. Core rewrites it every time it starts.
- Or open the address yourself, paste the token into **Admin token** at the top and click **Save**. Your browser remembers it.
- The token is in `data\admin_token.txt` (made for you on the first start), or `points.admin_token` in `config\config.yaml` if you set your own.
- Core never prints the whole token in its black window, so it can't leak when you share your screen.
- To change it: **Settings → Points, permissions + chat → Admin token** (**Show** reveals it). The dashboard switches to the new one as you save.
- To have the dashboard open by itself every time Core starts, set `core.open_dashboard: true` in `config\config.yaml`.

The top right says **Connected** when the page can talk to Core. A red line means the token is wrong or Core isn't running. The top bar also counts your **Users**, **Messages** and **Points in circulation**.

## The menu

| Group | Pages | Use it for |
|---|---|---|
| **On stream** | [Live controls](#live-controls), [Chat games](Chat-Games), [Status](#status), [Paid](Paid-List), [Credits list](End-Credits#the-credits-list-tick-off-who-youve-thanked) | Things you do while you're live |
| **Overlays** | [Sources & overlays](Overlays-in-OBS), [Credits](End-Credits), [Alerts](Alerts), [Chat overlay](Chat-Overlay-Look), [Stored files](Stored-Files), [Chat widgets](Chat-Widgets), [Audience looks](Audience-Looks) | How things look on stream and in Stream Rooms |
| **Games** | [Integrations](Chat-Commands#testing-a-command), plus a page for each plugin that has one (such as [Gamer Stonks](Gamer-Stonks)) | Testing commands, game panels |
| **People** | [Users & points](Chat-Points-and-People), [Chat history](Chat-History-and-Flags), [Red flags](Chat-History-and-Flags#red-flags) | Your chatters |
| **Settings** | [Core + chat platforms](Connecting-Chat-Platforms), [Plugins](Plugins), [Points, permissions + chat](Chat-Points-and-People), [Reactions](Chat-Reactions), [Command groups](Chat-Commands#command-groups), [Chat commands](Chat-Commands), Advanced | Setting things up |

## Live controls

The page to keep open while you stream. Everything you need mid-stream, on one page:

- **Platform chips** at the top: which platforms are connected. Any platform that needs a look gets a line saying why, with a link to fix it.
- **YouTube live video**: paste this stream's YouTube link (any form) and press **Connect**.
- **Credits**: **Roll credits**, **Play once**, **Loop**, **Pause**, **Restart roll** and the rest ([End credits](End-Credits)). While credits are off, a red line says so with a **Turn on** button.
- **Stage curtain**: **Reveal**, **Close**, **Open** the curtain in Stream Rooms.
- **Chat games**: what's on screen now, plus **Ask trivia**, **End poll**, **Lock prediction**, **Close rating** and **Clear boards**.
- **Test alerts**: fire a follow, sub, raid, Super Chat and the rest to the alerts overlay.
- **Try a chat command**: a dry run that reaches neither the game nor chat.

On the very first start, when nothing is switched on yet, Live controls says so and links straight to **Connect Kick, Twitch or YouTube**.

## Status

Shows what's running, and refreshes itself every ten seconds:

- each chat platform with "Connected · last message 26 s ago", or the reason it isn't connected in plain words (no YouTube video set, the stream isn't live yet, Kick refused the chat key...) with a link to the setting that fixes it. If a platform can't connect when Core starts, Core keeps trying by itself and Status says **retrying**,
- the command groups that are on,
- whether points and the chat log are on,
- your plugins.

![Status](images/status.jpg)

## Things that work on every page

- **Search**: press `/` anywhere. It finds pages *and* single settings, and jumps straight to them.

  ![Search finds settings as you type](images/search.jpg)

- **Save changes** sits at the top of every settings page. It names what you changed and haven't saved, saves it all in one go, and answers **Ctrl+S**. A page with unsaved edits gets an orange dot in the menu, and leaving it asks first.
- **Undo instead of "are you sure?"** Deleting a reaction, a command or a group, **Reset form to defaults** and **Unflag** show an **Undo** button (or **Ctrl+Z**) for ten seconds. Things that can't be undone, like merging two people, clearing the credits or **Start a new stream now**, still ask first.
- **Buttons answer next to themselves.** Giving points says "Gave 50 points to Bob (now 1,250)". If something fails (Core not running, wrong token), you get the reason in plain words.
- **Every page has its own address** (for example `/admin/#credits/style`), so the browser's Back button works and you can bookmark a page.
- **High contrast** (top right) switches to black and white with bigger outlines. It follows your system's "more contrast" setting until you pick.
- **On a phone or tablet** the menu folds into a **☰** button, so you can run the dashboard from beside the stream PC (on the same PC's browser, or see [Safety](Safety) for LAN mode).
- **Reload from disk** buttons ask first when you have unsaved edits, because they throw them away.

## When a setting needs a restart

Almost every setting applies the moment you save. The few that don't (turning a plugin on or off, Core's port, the log level) make a bar appear at the top: **Restart Core now**. Press it and Core stops and starts again by itself in a few seconds. Overlays and Stream Rooms reconnect on their own.

If you started Core some other way than **START Stream Core.bat**, the bar tells you to close the window and start it again instead.

If you edit `config\config.yaml` by hand while Core runs, it notices and reconnects only the platforms whose settings changed. (`core.watch_config: false` turns this off.)
