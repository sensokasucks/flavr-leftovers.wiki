# Files and folders

Everything is inside the `fridge-stream-core` folder (for example `C:\StreamTools\StreamCore\fridge-stream-core`). Your settings live in **config**, everything Core remembers lives in **data**. Keep those two and you keep everything ([Updating](Updating)).

## config: your settings

| Where | What |
|---|---|
| `config\config.yaml` | All your settings. The dashboard writes it; you can edit it by hand too (Core notices) |
| `config\commands.json` | The chat commands |
| `config\trivia.json` | Your trivia questions |
| `config\cast\*.json` | Movie-style credits layouts |

## data: what Core remembers

| Where | What |
|---|---|
| `data\stream_core.db` | Points, users, linked accounts, chat history, the Paid list, flags, streaks. **Back this up** |
| `data\admin_token.txt` | The dashboard password Core made for you. **Keep secret** |
| `data\Open dashboard.url` | Opens the dashboard signed in (rewritten every start) |
| `data\twitch_token.json` | Your Twitch sign-in. **Disconnect** deletes it. **Keep secret** |
| `data\kick_token.json` | Your Kick sign-in from **Connect Kick**. **Disconnect** deletes it. **Keep secret** |
| `data\audience_looks.json` | Stream Rooms' bubble and silhouette looks ([Audience looks](Audience-Looks)) |
| `data\credits_session.json` | Who's in this stream's credits and who you've ticked off ([End credits](End-Credits)) |
| `data\cast_overrides.json` | Names you pinned to a role in the movie-style credits |
| `data\chat_games.json` | What chat games keep between streams |
| `data\reactions_optout.json` | Who said `!nothrow` / `!throwok` |
| `data\media\` | [Stored files](Stored-Files) |
| `data\widgets\` | Imported [chat widgets](Chat-Widgets) |
| `data\avatars\` | Chatters' profile pictures |
| `data\plugins\` | Plugins' own databases (Gamer Stonks keeps its market here) |

## overlay: looks you changed

| Where | What |
|---|---|
| `overlay\alerts-custom.css`, `overlay\chat-custom.css` | Your custom CSS |
| `overlay\alerts-css\`, `overlay\chat-css\` | Extra saved stylesheets |
| `overlay\alerts-settings.json`, `overlay\chat-settings.json` | Skins and picture choices |

## Everything else

| Where | What |
|---|---|
| `plugins\` | Your plugins, one folder each (empty to start with) ([Plugins](Plugins)) |
| `.venv\` | Core's own copy of Python's packages. If Python ever gets confused, delete it and run the installer again |
| `INSTALL Stream Core.bat`, `START Stream Core.bat` | In the folder above `fridge-stream-core`: install or repair, and start |

## Back up

Close Core, then copy `config\` and `data\` somewhere safe. To restore, close Core and copy them back.
