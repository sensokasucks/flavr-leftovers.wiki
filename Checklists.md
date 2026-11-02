# Checklist index

> **For developers.** This page is a copy of [`checklists/INDEX.md`](https://github.com/sensokasucks/flavr-leftovers/blob/main/checklists/INDEX.md) in the repository. Streamers: start at [Home](Home).

| Feature | File | Touch this when you change… |
|---------|------|-----------------------------|
| Workshop conventions | [workshop-conventions.md](Checklist-Workshop-Conventions) | Ports, folders, bats, gitignore, rebrand, root README |
| Adapters / chat | [adapters-chat.md](Checklist-Adapters-Chat) | Kick / Twitch / YouTube, EventBus chat, chat overlay |
| Commands / permissions / groups | [commands-permissions-groups.md](Checklist-Commands-Permissions-Groups) | Router, `commands.json`, `command_groups`, `!permit` |
| Points / users / chat log | [points-users-chatlog.md](Checklist-Points-Users-Chatlog) | SQLite store, identity links, Admin Users / Chat History |
| Chat reactions | [reactions.md](Checklist-Reactions) | `core/reactions.py`, Config → Reactions, `/overlay/reactions.html`, game WebSocket frames |
| Chat games | [chat-games.md](Checklist-Chat-Games) | `core/chat_games/`, Admin Chat games page, `board` frames, streams / attendance tables |
| Paid list | [paid.md](Checklist-Paid) | `core/paid.py`, Admin → Paid, `/api/admin/paid*`, paid kinds on chat events |
| Alerts | [alerts.md](Checklist-Alerts) | Alert overlay, skins, custom CSS, test tab |
| Stored files | [stored-files.md](Checklist-Stored-Files) | `core/media_library.py`, `data/media/`, `/media/`, Stored files page, picture / sound slots |
| Audience looks | [audience-looks.md](Checklist-Audience-Looks) | `core/audience_looks.py`, Audience looks page, `audience_looks` `/ws` frames, Stream Rooms' bubble / silhouette keys |
| Chat widgets | [widgets.md](Checklist-Widgets) | `core/widget_store.py`, `/overlay/widget.html`, `/widget-frame/`, Chat widgets page, StreamElements / Streamlabs event shapes |
| Credits (Core) | [credits-core.md](Checklist-Credits-Core) | Built-in credits overlay, cast styles, Admin Credits |
| Gamer Stonks (the market) | [market.md](Checklist-Market) | Now a plugin in flavr-game-plugins; what Core still owes it |
| Admin hub | [admin-hub.md](Checklist-Admin-Hub) | `/admin/` tabs, save/merge, APIs |
| Overlays (shared) | [overlays.md](Checklist-Overlays) | Webpage sources, ports, query filters |
| Plugins (games + features) | [plugins.md](Checklist-Plugins) | `plugins/`, `core/plugins.py`, `core/plugin_api.py`, `core/plugin_manifest.py`, Settings → Plugins |

## Always-on companions

| If you edit | Also walk |
|-------------|-----------|
| `core/config.py` or Config tab save | workshop-conventions, commands-permissions-groups, admin-hub, plus every feature whose YAML block you touch |
| `admin/index.html` / `admin.js` | admin-hub + the tab’s feature file |
| Overlay HTML/JS | overlays + that feature |
| A game plugin | plugins + that game + commands-permissions-groups (and Gamer Stonks' checklist in flavr-game-plugins if it prices or pays) |
| New command token | commands-permissions-groups (conflicts / groups) |
