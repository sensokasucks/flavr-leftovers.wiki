# Game integrations

Each game needs its plugin from [flavr-game-plugins](https://github.com/sensokasucks/flavr-game-plugins) ([Plugins](Plugins)) and, for most, a small mod or helper program on the game's side, also in that download. Turning a game on or off needs a Core restart (the **Restart Core now** bar appears). Everything else applies at once.

| Game | Game side | Port | What chat gets |
|---|---|---|---|
| **Minecraft** | Two Fabric mods (client and server) | 3852, 3853 | Commands like `!spawn creeper`, `!give`; a stats overlay |
| **Factorio** | The **Fridge Factorio Stats** helper | 3847 | Stats overlays of its own (power, research, kills) |
| **Granvir** | The **Fridge Granvir Stats** game plugin (BepInEx) | 3855 | Co-op stats |
| **OpenTTD** | Nothing extra (Core joins the game's admin port), optional GameScript | 3977 | The Chat Fund: `!invest`, `!companies` |

## Minecraft

Two Fabric mods let chat reach into the game:

- the **client mod** reports the player's health, food, XP, armour and inventory for the stats overlay,
- the **server mod** runs chat commands and the Chat Dynamo.

1. Install the pre-built jars from flavr-game-plugins into your Fabric `mods` folder and start the game.
2. In Core, **Settings → Plugins → Minecraft**: tick it, type your **exact in-game name**, **Save & apply**, **Restart Core now**.
3. Add the **Metrics overlay** (`http://127.0.0.1:3850/overlay/overlay.html`) to OBS for the stats.

Commands such as `!spawn creeper` or `!give` are in the *minecraft* command group. They only accept a list of harmless mobs, items and effects: no Wither, no TNT, no command blocks. The **Minecraft panel** on **Games → Integrations** shows the player's health and lets you push metrics to the overlay.

## Factorio

Run the **Fridge Factorio Stats** helper next to the game. It reads power, research and kills over the game's RCON and serves stats overlays of its own at `http://127.0.0.1:3847/`. In Core, turn **Factorio** on under **Settings → Plugins**.

## Granvir

Install the **Fridge Granvir Stats** game plugin (BepInEx) from flavr-game-plugins. It reports co-op stats on port 3855. Turn **Granvir** on under **Settings → Plugins**.

## OpenTTD

Core joins the game's **admin port** and runs the **Chat Fund**:

- `!invest` turns chat points into company cash,
- `!companies` lists the companies,
- two overlays show the companies (`/overlay/openttd.html`) and a ticker (`/overlay/openttd-ticker.html`).

Its settings are on its card under **Settings → Plugins**: the host, admin port (3977) and the server's admin password, the points-to-pounds rate, limits, and whether to use the optional **FridgeChatFund** GameScript.

## Using game commands from flags

A [custom flag](Chat-History-and-Flags#custom-flags) can **Run a command** when someone says a phrase, for example `!spawn zombie {user}`, so chat can trigger game events with plain words.

## Safety

Game bridges (the Minecraft mods, the Factorio helper) only accept calls from Core, and Core only accepts game links from programs, never from web pages ([Safety](Safety)).
