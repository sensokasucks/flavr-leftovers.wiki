# Checklist index

| Feature | File | Touch this when you change… |
|---------|------|-----------------------------|
| Workshop conventions | [workshop-conventions.md](Checklist-Workshop-Conventions) | Ports, folders, bats, gitignore, rebrand, root README |
| Adapters / chat | [adapters-chat.md](Checklist-Adapters-Chat) | Kick / Twitch / YouTube, EventBus chat, chat overlay |
| Commands / permissions / groups | [commands-permissions-groups.md](Checklist-Commands-Permissions-Groups) | Router, `commands.json`, `command_groups`, `!permit` |
| Points / users / chat log | [points-users-chatlog.md](Checklist-Points-Users-Chatlog) | SQLite store, identity links, Admin Users / Chat History |
| Chat reactions | [reactions.md](Checklist-Reactions) | `core/reactions.py`, Config → Reactions, `/overlay/reactions.html`, game WebSocket frames |
| Chat games | [chat-games.md](Checklist-Chat-Games) | `core/chat_games/`, Admin Chat games page, `board` frames, streams / attendance tables |
| Alerts | [alerts.md](Checklist-Alerts) | Alert overlay, skins, custom CSS, test tab |
| Credits (Core) | [credits-core.md](Checklist-Credits-Core) | Built-in credits overlay, cast styles, Admin Credits |
| Fridge Market | [market.md](Checklist-Market) | Tape, vaults, dividends, Market tab, game pricing |
| Admin hub | [admin-hub.md](Checklist-Admin-Hub) | `/admin/` tabs, save/merge, APIs |
| Overlays (shared) | [overlays.md](Checklist-Overlays) | Webpage sources, ports, query filters |
| Game plugins | [plugins.md](Checklist-Plugins) | `plugins/`, `core/plugins.py`, `core/plugin_api.py`, `core/plugin_manifest.py`, Settings → Game plugins |
| Minecraft | [minecraft.md](Checklist-Minecraft) | Fabric mods, NeoForge, dynamo/vault/chest, :3852/:3853 |
| Factorio | [factorio.md](Checklist-Factorio) | Stats bridge :3847, Chat Dynamo, vaults |
| Granvir | [granvir.md](Checklist-Granvir) | BepInEx plugin, mock :3855, host-only writes |
| OpenTTD | [openttd.md](Checklist-Openttd) | Admin Port, Chat Fund, FridgeChatFund GS |
| Chat Credits (standalone) | [chat-credits-standalone.md](Checklist-Chat-Credits-Standalone) | `:3854` app — only if that package is in play |
| Reactive Image | [reactive-image.md](Checklist-Reactive-Image) | Native avatar :3851 |

## Always-on companions

| If you edit | Also walk |
|-------------|-----------|
| `core/config.py` or Config tab save | workshop-conventions, commands-permissions-groups, admin-hub, plus every feature whose YAML block you touch |
| `admin/index.html` / `admin.js` | admin-hub + the tab’s feature file |
| Overlay HTML/JS | overlays + that feature |
| A game plugin | plugins + that game + market (if it prices or pays) + commands-permissions-groups |
| New command token | commands-permissions-groups (conflicts / groups) |
