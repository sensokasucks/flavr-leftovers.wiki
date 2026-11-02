# Keeping things safe

Stream Core is built to be safe by default. What it does for you, and the few things you should do.

## What Core does for you

- **It only listens on your own PC** (`127.0.0.1`, port 3850). Nothing it serves is reachable from the internet. Don't open port 3850 in your router.
- **Other websites can't use it.** Core refuses requests that come from other web pages or that name another host, even pages running on your own PC, so a page you visit can't change your settings or hand out points.
- **Web pages can't pretend to be a game.** The links Stream Rooms and the game helpers use (which can post replies, refund or pay points) refuse anything that comes from a browser. Stream Rooms and the game bridges work as normal.
- **Chat widgets are walled off** in a sandboxed frame: they can't see your dashboard sign-in or change any settings.
- **The admin token isn't printed** in full in the black window, so it can't leak when you share your screen. `data\Open dashboard.url` signs you in instead.
- **CSV downloads are spreadsheet-safe**: chat lines that look like formulas can't run as formulas.
- **Downloads are capped**: big Stored files and widget zips are refused.

## Sign-ins

| Sign-in | What Core can do with it | Where it's kept | To cancel |
|---|---|---|---|
| **Connect Twitch** | Read chat, receive paid events (power-ups, celebrations, charity, Hype Trains), look up chatter pictures. It asks Twitch for chat-posting permission, but Core doesn't post in Twitch chat today. | `data\twitch_token.json` | **Disconnect**, or Twitch → Settings → Connections |
| **Connect Kick** | Post into your Kick chat (today only **Send test message**) | `data\kick_token.json` | **Disconnect** |

Both are only ever sent to Twitch or Kick, and the sign-in happens between your PC and the platform, without anyone else's server. Core never sees your passwords.

**Keep secret:** your **admin token**, your **Kick Client Secret**, and the files `config\config.yaml`, `data\twitch_token.json` and `data\kick_token.json`. Don't show them on stream or share them. If one leaks: change the admin token (below), or make a new Kick secret and press **Connect Kick** again, or **Disconnect** and reconnect Twitch.

## What you should do

- **Change the admin token** if it was ever on screen: **Settings → Points, permissions + chat → Admin token** (**Show** reveals it). The dashboard switches to the new one as you save.
- **Write admin and mod names with their platform** (`twitch:name`, `kick:name`, `youtube:UC…`), so nobody can register your mod's name on another platform ([Admins, mods and permissions](Admins-Mods-and-Permissions)).
- **Only install plugins you trust.** Plugins are *not* walled off: they run inside Core with full access to your PC.
- **Import widgets from people you trust**, even though they're walled off.
- **Back up `data\`** now and then (points, chat history, Paid list, stored files, sign-ins).

## LAN mode (advanced)

To run the dashboard from a tablet or another PC on your home network, Core can listen on your LAN: **Settings → Advanced**. Only do this on a network you trust. In LAN mode, a game on another device must also send the admin token; games on the same PC need nothing.
