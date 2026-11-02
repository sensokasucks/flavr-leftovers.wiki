# Stream Core: install it and get it running

**Fridge Stream Core** reads your Kick, Twitch and YouTube chat on your own PC and feeds it to your stream: the chat overlay, alerts, end credits, chat points, chat games, and the audience in [Stream Rooms](https://github.com/sensokasucks/stream-rooms/wiki).

This page takes you from nothing to a working chat overlay, one small step at a time. It's written for people who aren't comfortable with computers: you never have to type commands, and every step is a click or a double-click. **It takes about 15 minutes, once.** After that, starting it is one double-click.

*For Stream Core 2026.11.1 (released 2 November 2026).*

![Live controls, the page you keep open while you stream](images/dash-tour.jpg)

> **Already installed?** Jump to [Every time you stream](#every-time-you-stream), or pick a feature from the menu on the right. The [Feature guide](#feature-guide) at the bottom lists every page.

---

## Before you start

You need:

- **A Windows PC** (the one you stream from).
- **An internet connection** (the installer downloads a few things).
- **Your channel name** on each platform you use. It's the last part of your channel's web address: for `twitch.tv/sensoka` it's `sensoka`.
- **OBS** (or XSplit) if you want the chat on your stream.

You don't need to know any programming.

> **Tip: pick one home for your stream tools.** This guide uses a folder called `C:\StreamTools`. Putting Stream Core, Stream Rooms and the other tools side by side there makes them easy to find later. Avoid `Program Files` and OneDrive folders.

---

## Step 1: Install Python

Stream Core is written in a language called Python, so Windows needs Python first. You only ever do this once.

1. Go to **[python.org/downloads](https://www.python.org/downloads/)**.
2. Click the big yellow **Download Python** button. Any version from 3.10 up works.
3. Open the file you just downloaded (it's in your **Downloads** folder).
4. **Important:** if the first screen has a box at the bottom that says **Add python.exe to PATH**, tick it. If you miss this box, Stream Core can't find Python later.
5. Click **Install Now** and wait until it says it's finished.
6. If the last screen offers **Disable path length limit**, click it, then click **Close**.

> **The installer looks different?** Newer versions of Python come with a "Python install manager" instead. That's fine: let it finish, and if a black window later asks whether to install a Python version, type `Y` and press **Enter**.

## Step 2: Download Stream Core

1. Go to **[github.com/sensokasucks/flavr-leftovers/releases](https://github.com/sensokasucks/flavr-leftovers/releases)**.
2. The newest version is at the top (**Stream Core v2026.11.1**, with a green **Latest** label). Under **Assets**, click **Source code (zip)**.
3. Open your **Downloads** folder. Right-click the zip (its name starts with `flavr-leftovers`) and choose **Extract All...**
4. Where it asks for a folder, type `C:\StreamTools` and click **Extract**.
5. Open `C:\StreamTools`. There's a new folder whose name starts with `flavr-leftovers`. Right-click it, choose **Rename**, and call it `StreamCore`.
6. Open `C:\StreamTools\StreamCore`. You should see **INSTALL Stream Core.bat**, **START Stream Core.bat** and a folder called **fridge-stream-core**.

> **Don't run it from inside the zip.** If you double-click the zip instead of extracting it, Windows only shows a preview, and nothing will work from there. Always use **Extract All** first.

> **Can't see ".bat" at the end of the names?** That's normal: Windows hides it. The files show as **INSTALL Stream Core** and **START Stream Core**, with a gear-like icon.

## Step 3: Run the installer

1. Double-click **INSTALL Stream Core.bat**.
2. A black window opens and text scrolls past. This is normal: it's setting up Stream Core's own private copy of Python's packages and downloading what it needs. It takes a minute or two. Don't close it.
3. When it says **Install finished**, it asks: `Run the first-run setup wizard now? (Y/n):` Press **Enter** to say yes.

> **"Windows protected your PC"?** Windows warns about files downloaded from the internet. Click **More info**, then **Run anyway**.

> **"Python was not found"?** Go back to Step 1, run the Python installer again, and make sure **Add python.exe to PATH** is ticked. Then restart the PC and try again.

## Step 4: Answer the setup wizard

The wizard asks a few questions in the same black window. Type your answer and press **Enter**. If you're not sure, just press **Enter**: it keeps the answer shown in `[brackets]`, and you can change everything later on the dashboard.

| The wizard asks | What to type |
|---|---|
| Enable Kick chat? (y/N) | `y` if you stream on Kick, otherwise just Enter |
| Kick channel slug | your Kick channel name (the part after `kick.com/`); pasting the whole link works too |
| chatroom_id (leave blank to skip) | just Enter: Stream Core finds it by itself |
| Enable Twitch chat? (y/N) | `y` if you stream on Twitch |
| Twitch channel | your Twitch channel name (the part after `twitch.tv/`) |
| Enable YouTube chat? (y/N) | `y` if you stream on YouTube. When it asks for the live video, just press Enter: it changes every stream, and [Step 7](#step-7-check-your-chat-platforms) shows the easy place to paste it. Leave the mode on `innertube`. |
| Admin usernames | your own channel name, written `twitch:yourname` or `kick:yourname` (the wizard suggests it). Add trusted friends with commas between names. |
| Mod usernames | your moderators' names, or just Enter |
| Enable chat points? | Enter (off) unless you want viewers to earn points |
| Save chat history to disk? | Enter (off) unless you want a record of chat |

Somewhere in the middle it says it **made an admin token**. That's the password for Stream Core's control page (the dashboard). You don't need to copy it: Stream Core makes a shortcut that signs you in by itself (Step 6).

When the wizard says **Saved configuration**, press any key to close the window.

## Step 5: Start Stream Core

1. Double-click **START Stream Core.bat** (in `C:\StreamTools\StreamCore`).
2. A black window opens and says **Starting Fridge Stream Core...**, followed by a few lines of text.

**That black window is Stream Core.** Leave it open the whole time you stream. You can make it small or move it out of the way, but don't close it: closing it turns Stream Core off.

> **Windows Firewall asks about Python?** Stream Core only talks to your own PC, so you can click **Cancel**. It works either way.

## Step 6: Open the dashboard

The dashboard is where you control Stream Core. It opens in your normal web browser, but it runs on your own PC: nobody else can see it.

1. Open the folder `C:\StreamTools\StreamCore\fridge-stream-core\data`.
2. Double-click **Open dashboard.url**. Your browser opens the dashboard, already signed in.

> **Make it one click next time.** Right-click **Open dashboard.url**, choose **Show more options** (Windows 11), then **Send to → Desktop (create shortcut)**. Or press **Ctrl+D** while the dashboard is open to bookmark it.

The dashboard's address is `http://127.0.0.1:3850/admin/`. If you open that address yourself and see a red line about the admin token, paste the token into the **Admin token** box at the top and click **Save**. The token is in `fridge-stream-core\data\admin_token.txt` (open it with Notepad).

![The Admin token box at the top of the dashboard](images/install-admin-token.jpg)

The top right says **Connected** when the page can talk to Stream Core. On the very first start, **Live controls** says nothing is switched on yet and links straight to the chat platform settings.

## Step 7: Check your chat platforms

1. In the menu on the left, under **Settings**, click **Core + chat platforms**.
2. Each platform has a card. For every platform you stream on: tick **Enabled**, and check the **Channel** is your channel name.
3. Click **Save & apply**. The platform connects straight away; no restart needed.

![The chat platform settings: tick Enabled and type your channel name](images/cfg-platforms.jpg)

**YouTube** works a little differently: it needs the link of **today's** live video, and that changes every stream. When your YouTube stream is set up (or scheduled), copy its link from the address bar, the **Share** button or YouTube Studio. Then, on **Live controls**, paste it into **YouTube live video** and press **Connect**. If you're not live yet, YouTube shows **retrying** and connects by itself once the stream starts.

**Optional, Twitch pictures and paid events:** to show your Twitch chatters' profile pictures (and get bits power-ups, celebrations, charity and Hype Trains as alerts), press **Connect Twitch** on the Twitch card. A short code appears with a link to `twitch.tv/activate`. Open the link, type the code, click **Activate** and then **Authorize**. Use your channel's own account. A few seconds later the card says **connected as** your name. You only do this once.

**Optional, Kick:** reading Kick chat needs no sign-in. **Connect Kick** is only for letting Stream Core post into your Kick chat, and takes about five minutes to set up once. See [Connecting chat platforms](Connecting-Chat-Platforms#connect-kick-optional).

To check it's all working, click **Status** in the menu: each platform you turned on should say **Connected**.

## Step 8: Put the chat on your stream (OBS)

Each thing Stream Core shows on stream (chat, alerts, end credits) is a small web page that OBS shows as a **Browser source**.

1. In the dashboard, click **Sources & overlays** (under **Overlays**). Find **Chat overlay** and click **Copy** next to it.

   ![Sources & overlays: every address, with a Copy button](images/sources.jpg)

2. In OBS, under **Sources**, click the **+** button and choose **Browser**.
3. Name it "Chat" and click **OK**.
4. Click in the **URL** box, delete what's there, and paste with **Ctrl+V**. It should say `http://127.0.0.1:3850/overlay/chat.html`.
5. Set **Width** to `500` and **Height** to `700` (or 1920 × 1080 and crop later), then click **OK**.
6. Drag and resize the chat in your OBS preview to where you want it.

The background is see-through, so you only see something once people chat. To test it, type a message in your own channel's chat: it shows up in the OBS preview a moment later.

Do the same for **Stream alerts overlay** (follows, subs, raids), **Replies + boards overlay** (Core's answers and chat games boards) and **End credits overlay** if you want those. Use 1920 × 1080 for those three. The replies overlay is off until you tick **Replies overlay on** in its **Customise** panel.

> **XSplit** works the same way: add a **Webpage** source and paste the same address.

> **Want a different look?** **Customise** next to each overlay lets you pick options by clicking, and writes the address for you. **Chat overlay** in the menu changes the chat's style. See [Overlays in OBS](Overlays-in-OBS) and [Chat overlay look](Chat-Overlay-Look).

You're done: your chat is on your stream.

---

## Every time you stream

1. Double-click **START Stream Core.bat** and leave the black window open.
2. Streaming on YouTube? Paste the new live link on **Live controls** and press **Connect**.
3. Start Stream Rooms if you use it, then OBS.
4. Glance at **Status**: everything connected?
5. Keep the dashboard open on **Live controls**: from there you roll the end credits, test alerts, run the Stream Rooms curtain and chat games.

When you're done, close the black window (or click in it and press **Ctrl+C**).

## Updating to a newer version

Your settings live in two folders inside `fridge-stream-core`: **config** and **data**. Keep those and you keep everything: settings, sign-ins, points, chat history, stored files and looks. The full list of what to copy is on [Updating](Updating). The short version:

1. Close Stream Core.
2. Rename your old folder from `StreamCore` to `StreamCore-old`.
3. Download and extract the new version exactly like [Step 2](#step-2-download-stream-core), and name it `StreamCore`.
4. Copy the **config** and **data** folders (and any folders inside **plugins**) from `StreamCore-old\fridge-stream-core` into the new `StreamCore\fridge-stream-core`. Say **Replace** if Windows asks.
5. Double-click **INSTALL Stream Core.bat** again. When it asks about the wizard, type `n` and press **Enter**: your settings are already there.
6. Start Stream Core as usual. Once everything works, you can delete the old folder.

Read the release notes before you update: they say when you need to do something extra. **2026.11.1** adds [Audience looks](Audience-Looks) (for Stream Rooms 2026.11.1), [Connect Kick](Connecting-Chat-Platforms#connect-kick-optional) and the [Credits list](End-Credits#the-credits-list-tick-off-who-youve-thanked).

## Optional: plugins for games

Stream Core can also connect to Minecraft, Factorio, Granvir and OpenTTD, and run the Gamer Stonks points market. Those come separately so the basic install stays small. See [Plugins](Plugins). You can skip this entirely if you don't stream those games.

## If something goes wrong

| What you see | What to do |
|---|---|
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| "Python was not found" | Install Python again (Step 1) with **Add python.exe to PATH** ticked, restart the PC, then run **INSTALL Stream Core.bat** again. |
| "Virtual environment not found" | The install didn't finish. Run **INSTALL Stream Core.bat** again. |
| "pip install failed" | The download was blocked or cut off. Check your internet, then run **INSTALL Stream Core.bat** again. Your settings are safe. |
| The dashboard page won't load | The black Stream Core window isn't open. Start it with **START Stream Core.bat**. |
| The dashboard shows a red line about the token | Double-click `data\Open dashboard.url`, or paste the token from `data\admin_token.txt` and click **Save**. |
| No chat arrives | Go to **Status**: is the platform connected, and if not, why? Then **Core + chat platforms**: is it **Enabled** and is the channel name spelled right? On YouTube, the video link is new every stream. |
| The chat overlay in OBS stays empty | That's normal until someone chats. Check the OBS address is exactly `http://127.0.0.1:3850/overlay/chat.html` and that Stream Core is running. |
| The black window closed by itself | Start it again and read the last lines before it closes. Running **INSTALL Stream Core.bat** again repairs it without touching your settings. |

More fixes are on [Troubleshooting](Troubleshooting).

Stream Core only listens on your own PC (`127.0.0.1`, port **3850**). Nothing is opened to the internet.

---

## Feature guide

Each page goes into one part of Stream Core in depth.

**Getting around**

- [The dashboard](Dashboard): Live controls, Status, search, saving and undo.

**Chat**

- [Connecting chat platforms](Connecting-Chat-Platforms): Kick, Connect Kick, Twitch, Connect Twitch, YouTube, chat smoothing, profile pictures.
- [Admins, mods and permissions](Admins-Mods-and-Permissions)
- [Chat points and people](Chat-Points-and-People): points, Users & points, linking accounts.
- [Chat history and flags](Chat-History-and-Flags): saving chat, clearing it, red flags, custom flags.
- [The Paid list](Paid-List): every tip and sub, with a tick box.

**What chat can do**

- [Chat commands](Chat-Commands): command groups, editing commands, the tester.
- [Chat reactions](Chat-Reactions): tomatoes, signs, confetti in Stream Rooms.
- [Chat games](Chat-Games): polls, predictions, duels, slots, heists, trivia, crowd moments.
- [Alerts](Alerts): follows, subs, tips, with your own pictures, sounds and CSS.
- [End credits](End-Credits): the credits roll and the Credits list.

**On screen**

- [Overlays in OBS](Overlays-in-OBS): every overlay address and switch.
- [Chat overlay look](Chat-Overlay-Look): skins, CSS, free templates.
- [Stored files](Stored-Files): one library for pictures, videos, sounds and fonts.
- [Chat widgets](Chat-Widgets): StreamElements and Streamlabs code widgets.
- [Audience looks](Audience-Looks): bubbles and silhouettes for Stream Rooms. *New*
- [Stream Rooms](Stream-Rooms): what Core does for the 3D audience.

**Plugins and games**

- [Plugins](Plugins): adding a game or a feature.
- [Gamer Stonks](Gamer-Stonks): the points stock market.
- [Game integrations](Game-Integrations): Minecraft, Factorio, Granvir, OpenTTD.
- [Companion apps](Companion-Apps): Chat Credits, Reactive Image, Stream Rooms.

**Help**

- [Keeping things safe](Safety)
- [Updating](Updating) and [Releases](Releases)
- [Troubleshooting](Troubleshooting)
- [Files and folders](Files-and-Folders)
- [Quick reference](Quick-Reference)
- [Glossary](Glossary)
