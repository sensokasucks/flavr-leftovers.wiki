# Updating Stream Core

New versions come out on the [Releases page](https://github.com/sensokasucks/flavr-leftovers/releases). **Read the release notes before you update**: they say when you need to do something extra, like pressing **Reconnect** for Twitch, or when Stream Rooms needs updating too.

Your settings and everything Core remembers live in the **config** and **data** folders inside `fridge-stream-core`. Keep those and you keep everything.

## Step by step

1. **Stop Core**: close its black window.
2. **Back up** the `fridge-stream-core\config` and `fridge-stream-core\data` folders by copying them somewhere safe (a USB stick, or a `Backup` folder).
3. **Rename** your old folder, for example from `C:\StreamTools\StreamCore` to `C:\StreamTools\StreamCore-old`.
4. **Download** the new version's **Source code (zip)** from the [Releases page](https://github.com/sensokasucks/flavr-leftovers/releases), **Extract All** into `C:\StreamTools`, and rename the new folder to `StreamCore` ([Home, Step 2](Home#step-2-download-stream-core)).
5. **Copy these** from your **old** `fridge-stream-core` folder into the **new** one, and say **Replace** if Windows asks:

| Copy this | It holds |
|---|---|
| `config\config.yaml` | All your settings |
| `config\commands.json` | Your chat commands, if you changed any |
| `config\trivia.json`, `config\cast\` | Your trivia questions and movie credits styles, if you made any |
| `data\` (the whole folder) | Points, users, chat history, the Paid list, Stored files, widgets, Audience looks, the credits session, the Twitch and Kick sign-ins |
| `plugins\` (the folders inside) | Your plugins |
| `overlay\alerts-custom.css`, `overlay\chat-custom.css` | Your custom CSS |
| `overlay\alerts-css\`, `overlay\chat-css\` | Your extra saved stylesheets, if any |
| `overlay\alerts-settings.json`, `overlay\chat-settings.json` | Skins and picture choices |

6. Double-click **INSTALL Stream Core.bat** in the new folder. When it asks about the wizard, type `n` and press **Enter**: your settings are already there.
7. Start Core as usual with **START Stream Core.bat**, and check **Status**.

> **Tip:** keep the old folder for a week. If anything is wrong, close Core, swap the folder names back and you're where you were.

## What's new in 2026.11.1

- **[Audience looks](Audience-Looks)** (Overlays → Audience looks): Stream Rooms' bubble colours and silhouettes are set here now. Needs **Stream Rooms 2026.11.1**.
- **[Connect Kick](Connecting-Chat-Platforms#connect-kick-optional)**: optional; lets Core post into your Kick chat.
- **[Credits list](End-Credits#the-credits-list-tick-off-who-youve-thanked)** (On stream → Credits list): tick off who you've thanked.
- Code comments for people throughout; nothing else Core does has changed.

Nothing extra to do when updating from 2026.10.15. From an older version, read every release note in between (for example, 2026.10.12 needs one **Reconnect** for Twitch, and made the market a plugin).

The full history is on [Changelog](Stream-Core-Changelog).

## Something broke after updating

- **"Missing a Python package"**: run **INSTALL Stream Core.bat** again (answer `n` to the wizard).
- **Settings are back to defaults**: you didn't copy `config\config.yaml`. Copy it from the old folder and restart Core.
- **Points are gone**: you didn't copy `data\`. Copy it from the old folder (with Core closed).
- **A plugin's card is missing**: copy its folder into `plugins\` and restart Core.
