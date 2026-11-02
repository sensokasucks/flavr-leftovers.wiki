# Troubleshooting

Start with **On stream → Status**. It says what's connected and, if something isn't, why in plain words, with a link to the setting that fixes it.

![On stream → Status](images/status.jpg)

## Starting Core

| Problem | Try this |
|---|---|
| Double-clicking the bat file flashes a window and nothing happens | Python isn't installed, or **Add python.exe to PATH** wasn't ticked. Install Python again with that box ticked ([Home, Step 1](Home#step-1-install-python)). |
| "Missing a Python package" | Run **INSTALL Stream Core.bat** again (answer `n` to the wizard). It repairs Core's packages without touching your settings. |
| The black window closed with an error | Start it again and read the last lines. Running **INSTALL Stream Core.bat** again fixes most of them. |
| "Address already in use" / port 3850 is busy | Core is already running (look for a second black window), or another app took port 3850. Close the other copy. |
| Python is confused after an update | Delete the `.venv` folder inside `fridge-stream-core` and run **INSTALL Stream Core.bat** again. |

## The dashboard

| Problem | Try this |
|---|---|
| The dashboard says the token is wrong | Double-click `data\Open dashboard.url`. Or paste the token from `data\admin_token.txt` and click **Save**. |
| The page doesn't open at all | Is the black window open? The address is `http://127.0.0.1:3850/admin/`. |
| A setting didn't take | Most apply as you **Save**. Turning plugins or games on or off needs **Restart Core now**. |

## Chat platforms

| Problem | Try this |
|---|---|
| Nothing arrives from a platform | **Status** says why. Check **Enabled** and the channel name under **Settings → Core + chat platforms**. |
| YouTube chat stopped after last stream | The video link is new every stream: paste it on **Live controls** and press **Connect**. |
| Kick can't find the chat room | Open `https://kick.com/api/v2/channels/YOUR_NAME` in your browser, find `"chatroom": {"id": …}` and put that number in **Settings → Advanced → Chatroom ID**. |
| Twitch power-ups, charity or Hype Trains don't show | Connect Twitch with the **channel owner's** account, and press **Reconnect** if the card asks. |
| Chat comes in bursts | That's the platform. Mostly YouTube. Turn on [Chat smoothing](Connecting-Chat-Platforms#youtube-chat-comes-in-clumps). |

## Connect Kick

| Problem | Try this |
|---|---|
| Kick says the redirect URL doesn't match | In your Kick app, the redirect must be exactly `http://localhost:3850/kick/callback`. |
| Kick won't let you make an app | Turn on two-factor sign-in (2FA) on your Kick account first. |
| "Send test message" fails | Press **Connect Kick** again; the app needs the **user:read** and **chat:write** scopes. If you made a new Client Secret, paste it in first. |

More on [Connecting chat platforms](Connecting-Chat-Platforms#connect-kick-optional).

## Overlays and alerts

| Problem | Try this |
|---|---|
| An overlay is blank in OBS | Is Core running? Is the address right (try it in a browser tab)? Right-click the source → **Refresh**. |
| The replies overlay shows nothing | It's off until you tick **Replies overlay on** in its Customise panel. |
| Alerts don't show | Is the alerts overlay in OBS? Fire a test from **Live controls**. Check the source's address for filters (`kinds=`, `min=`) that skip that alert. |
| No sound from alerts or chat | Sounds play in OBS and XSplit by themselves. In a normal browser tab, click the page once first (a browser rule). Check **Sound volume**. |
| A Stored file doesn't show | Check its name on **Overlays → Stored files**; names are exact. Very big files are refused. |

## Commands, points, reactions, credits

| Problem | Try this |
|---|---|
| A chat command does nothing | Is its group on (**Command groups**)? Its permission? Another command with the same name? Try it in the **Command tester**. |
| `!points` says points are off | Tick **Chat points** under **Settings → Points, permissions + chat**. |
| Tomatoes don't fly | **Reactions on**? The reaction's permission, cooldown and cost? Without Stream Rooms, add the reactions overlay. |
| Credits are empty | Tick **Credits on** on the Credits page. The list fills as people chat. |
| A mod can't use mod commands | Add them to Core's **Mods** list, with their platform (`twitch:name`). Platform mod badges only count for chat games ([Admins, mods and permissions](Admins-Mods-and-Permissions)). |

## Plugins

| Problem | Try this |
|---|---|
| A plugin's card is missing | Its folder must be directly in `plugins\` (`plugins\stonks\plugin.json`). Restart Core. |
| A plugin setting didn't take | Turning plugins on or off needs **Restart Core now**. |

## Stream Rooms

| Problem | Try this |
|---|---|
| Stream Rooms says it isn't connected | Start Core first. In Stream Rooms' Chat tab, the Core address is `ws://127.0.0.1:3850/ws`; click **Retry now**. |
| Audience looks don't change in Stream Rooms | Both must be **2026.11.1** or newer. Change and **Save** something on **Overlays → Audience looks** once: Stream Rooms keeps its own look until you've edited Core's ([Audience looks](Audience-Looks)). |
| Someone's picture keeps coming back | Take their name off **Never show a picture for** in Core *and* **Hide pictures of** in Stream Rooms. |

## Still stuck?

Copy the last 30 lines of the black window and open an [issue](https://github.com/sensokasucks/flavr-leftovers/issues). Hide your admin token and any secrets first ([Safety](Safety)).
